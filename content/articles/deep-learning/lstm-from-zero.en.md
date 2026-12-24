<style>
  .slider-stage { padding-bottom: 20px; }
  .slider-grid { display: grid; grid-template-columns: minmax(0, 1fr) 252px; gap: 20px; align-items: stretch; }
  .slider-panel { border-left: 1px solid #ECE9E0; padding: 10px 2px 10px 20px; display: flex; flex-direction: column; justify-content: center; }
  .range-label { font-size: 13px; color: #5E5850; text-transform: uppercase; letter-spacing: .06em; font-weight: 800; }
  .slider-panel input[type="range"] { width: 100%; accent-color: #3576C0; min-height: 44px; cursor: pointer; }
  .live-number { font-size: 30px; line-height: 1; font-weight: 800; margin: 8px 0 4px; color: #3576C0; }
  .live-number.small { font-size: 22px; }
  .live-caption { color: #5E5850; font-size: 14px; line-height: 1.45; margin-bottom: 6px; }
  .toggle-row { display: flex; gap: 8px; margin: 4px 0 12px; flex-wrap: wrap; }
  .toggle-row button { min-height: 40px; padding: 7px 13px; border-radius: 9px; border: 1px solid #C9C2B8; background: #fff; color: #111; font: inherit; font-size: 14px; font-weight: 750; cursor: pointer; }
  .toggle-row button[aria-pressed="true"] { color: #fff; background: #1b1d26; border-color: #1b1d26; }
  .ls-axis { stroke: #C9C2B8; stroke-width: 1.5; }
  .ls-grid { stroke: #ECE9E0; stroke-width: 1.4; }
  .ls-tick { font-size: 13px; fill: #5E5850; font-family: Helvetica, Arial, sans-serif; }
  .ls-cap { font-size: 12.5px; fill: #5E5850; letter-spacing: .04em; text-transform: uppercase; font-family: Helvetica, Arial, sans-serif; }
  .prose pre { width: 0; min-width: 100%; box-sizing: border-box; }
  .prose .lstm-table { overflow-x: auto; width: 0; min-width: 100%; margin: 1.5em 0; position: relative; }
  .prose .lstm-table table { margin: 0; }
  .prose .lstm-table td:not(:first-child) { white-space: nowrap; }
  .prose .worked-trace-note:empty { display: none; }
  @media (min-width: 761px) and (max-width: 820px) { .prose .worked-trace-row:has(.worked-trace-note:empty) { grid-template-columns: max-content minmax(0, 1fr); } }
  .prose .math-display { width: 0; min-width: 100%; box-sizing: border-box; }
  .prose .stage, .prose .slider-stage, .prose .worked-example, .prose .lstm-chart { width: 0; min-width: 100%; box-sizing: border-box; }
  .prose .stage-figure .is-focus .svg-math > span:not(.katex) { font-weight: 700; }
  .prose .stage-notes .katex-display { padding-bottom: .35em; }
  .prose .lstm-chart { margin: 22px 0; }
  .prose .lstm-chart svg { width: 100%; max-width: 680px; display: block; margin: 0 auto; }
  .prose .stage-figure .svg-math { white-space: nowrap; }
  @media (max-width: 760px) {
    .slider-grid { grid-template-columns: 1fr; }
    .slider-panel { border-left: 0; border-top: 1px solid #ECE9E0; padding: 16px 4px 2px; }
    .prose .worked-trace-row { grid-template-columns: minmax(0, 1fr); gap: 4px; }
    .prose .worked-trace-math { overflow-x: auto; overflow-y: hidden; }
  }
</style>

<p class="lead">
  LSTM (long short-term memory) is an RNN cell with two additions: a second state vector, the memory <span class="math-inline" data-tex="c_t"></span>, and three sigmoid layers called gates. The memory changes only elementwise: part of the old content is erased, and part of the new content is written in. So when the gradient goes one step back in time along the memory, it is multiplied by the forget gate values instead of a weight matrix, and the network can learn to carry information across dozens of time steps.
</p>

<p>
  This article continues <a href="article.html?slug=rnn-from-zero">the RNN from scratch</a> and has the same structure: the cell piece by piece, the forward and backward passes by hand on the same sentence ⟨BOS⟩ you will pass, tensor shapes, and three versions of the code. The weights are chosen so that exactly that RNN sits inside the LSTM: the candidate <span class="math-inline" data-tex="g_t"></span> uses the matrices <span class="math-inline" data-tex="W_{xh}, W_{hh}, b_h"></span> from that article, and the output layer is shared too. In the second example the answer depends on a token that was 50 time steps ago, and there the RNN and the LSTM are actually trained.
</p>

<div class="semantic-key" aria-label="Color code of the article">
  <span><i style="background:#3576C0"></i>memory c and elementwise operations</span> <span><i style="background:#C29E08"></i>gates and candidate: trainable layers</span> <span><i style="background:#73B222"></i>output h and forward pass result</span> <span><i style="background:#C30B0A"></i>error and gradient</span>
</div>

<div class="callout-blue">
  <strong>How to use the interactives.</strong> Step through the scenes with the “Next” and “Back” buttons, or with the ← → keys when the scene is in focus: the part of the diagram being discussed stays bright. The formulas and numbers of a step are in its description below the buttons: first the formula in letters, then the same formula with numbers. Sliders change one number and redraw the plot at once.
</div>

## Part 1. Where an RNN stops learning

<p>
  In <a href="article.html?slug=rnn-from-zero">the article about RNNs</a> we derived the recursion of the backward pass, <span class="math-inline" data-tex="dh_{t-1} = \left(dh_t\odot(1-h_t^2)\right)W_{hh}^{\top}"></span>. A gradient that has gone <span class="math-inline" data-tex="k"></span> time steps back has been multiplied <span class="math-inline" data-tex="k"></span> times by <span class="math-inline" data-tex="W_{hh}^{\top}"></span> and <span class="math-inline" data-tex="k"></span> times by the derivative of <span class="math-inline" data-tex="\tanh"></span>. If this factor per time step is less than one, the signal from a distant token decays like a geometric progression, and the weights that could connect the answer to that token barely change.
</p>

### Working it out by hand: what is left of the gradient after two time steps

<p>
  Take the sentence from the RNN article and follow the gradient from the third time step to the first. Suppose the gradient <span class="math-inline" data-tex="(1;\,0)"></span>, a one in the first coordinate, has arrived at <span class="math-inline" data-tex="h_3"></span>. In an RNN a step back looks like this: multiply elementwise by the derivative of <span class="math-inline" data-tex="\tanh"></span>, that is, by <span class="math-inline" data-tex="1-h_t^2"></span>, and then multiply by <span class="math-inline" data-tex="W_{hh}^{\top}"></span>. The states come from that article: <span class="math-inline" data-tex="h_2 = (0.4371;\,0.4313)"></span>, <span class="math-inline" data-tex="h_3 = (-0.2748;\,0.3169)"></span>.
</p>

<div class="worked-example">
<div class="worked-label">RNN: from h₃ to h₁</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">formula</div><div class="math-display worked-trace-math" data-tex="dh_{t-1}=\left(dh_t\odot\left(1-h_t^2\right)\right)W_{hh}^{\top},\qquad W_{hh}^{\top}=\begin{bmatrix}0.4&amp;0.1\\-0.2&amp;0.5\end{bmatrix}"></div><div class="worked-trace-note">one step back in time</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">time step 3</div><div class="math-display worked-trace-math" data-tex="1-h_3^2=\left(0.9245;\ 0.8995\right),\qquad (1;\,0)\odot\left(0.9245;\ 0.8995\right)=\left(0.9245;\ 0.0000\right)"></div><div class="worked-trace-note">derivative of tanh at time step three</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">into h₂</div><div class="math-display worked-trace-math" data-tex="dh_2=\left(0.9245;\ 0.0000\right)\,W_{hh}^{\top}=\left(0.3698;\ 0.0924\right)"></div><div class="worked-trace-note">row times matrix: <span class="math-inline" data-tex="0.9245\cdot0.4 = 0.3698"></span> and <span class="math-inline" data-tex="0.9245\cdot0.1 = 0.0924"></span></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">time step 2</div><div class="math-display worked-trace-math" data-tex="1-h_2^2=\left(0.8090;\ 0.8140\right),\qquad dh_2\odot(1-h_2^2)=\left(0.2992;\ 0.0752\right)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">into h₁</div><div class="math-display worked-trace-math" data-tex="dh_1=\left(0.2992;\ 0.0752\right)\,W_{hh}^{\top}=\left(0.1046;\ 0.0675\right)"></div><div class="worked-trace-note"><span class="math-inline" data-tex="0.1046"></span> is left of the one, 9.6 times smaller</div></div>
</div>
</div>

<div class="worked-example">
<div class="worked-label">LSTM: from c₃ to c₁ along the memory line</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">formula</div><div class="math-display worked-trace-math" data-tex="dc_{t-1}=dc_t\odot f_t+\ldots"></div><div class="worked-trace-note">direct path: only the forget gates</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">numbers</div><div class="math-display worked-trace-math" data-tex="(1;\,0)\odot f_3\odot f_2=(1;\,0)\odot\left(0.8401;\ 0.7543\right)\odot\left(0.6650;\ 0.8155\right)=\left(0.5587;\ 0.0000\right)"></div><div class="worked-trace-note"><span class="math-inline" data-tex="0.8401\cdot0.6650 = 0.5587"></span></div></div>
</div>
<p class="worked-reading">Over two time steps the RNN kept 10 % of the gradient, and the LSTM memory line kept 56 %. The difference is still small. But in an RNN every time step multiplies by a matrix and by <span class="math-inline" data-tex="1-h^2"></span>, while in an LSTM it multiplies by a number <span class="math-inline" data-tex="f"></span> that the network can train up to 0.99 and higher. After 50 time steps this is the difference between <span class="math-inline" data-tex="10^{-14}"></span> and tens of percent (Part 6).</p>
</div>

### Experiment: remember the first token

<p>
  To see how this hurts training, we need a task where the answer depends only on a distant token. The vocabulary has four tokens: A, B, x, y. A sequence of length <span class="math-inline" data-tex="T"></span> starts with A or B, followed by <span class="math-inline" data-tex="T-1"></span> random x and y. At the last time step the network has to name the first token. By guessing at random it is right half of the time, and the loss is then <span class="math-inline" data-tex="\ln 2 = 0.693"></span>.
</p>

<p>
  The networks have the same size, <span class="math-inline" data-tex="H = 8"></span>: an RNN and three LSTMs that differ only in the initial bias of the forget gate: <span class="math-inline" data-tex="b_f = 1"></span>, <span class="math-inline" data-tex="3"></span> and <span class="math-inline" data-tex="5"></span> (Part 6 explains why it is there). The training is the same: Adam with step 0.01, batch 64, 3000 steps, gradient clipping by norm 1. For each length there are five runs with different initial weights. A run counts as successful if the accuracy on 2000 new sequences is above 95 %; in practice it is almost always either 100 % or about 50 %.
</p>

<div class="lstm-table"><table class="shape-table">
  <tr><th>successful runs</th><th><span class="math-inline" data-tex="T = 10"></span></th><th><span class="math-inline" data-tex="T = 20"></span></th><th><span class="math-inline" data-tex="T = 30"></span></th><th><span class="math-inline" data-tex="T = 50"></span></th><th><span class="math-inline" data-tex="T = 100"></span></th></tr>
  <tr><td>RNN</td><td>5 of 5</td><td>5 of 5</td><td>5 of 5</td><td>0 of 5</td><td>1 of 5</td></tr>
  <tr><td>LSTM, <span class="math-inline" data-tex="b_f = 1"></span></td><td>5 of 5</td><td>5 of 5</td><td>1 of 5</td><td>0 of 5</td><td>0 of 5</td></tr>
  <tr><td>LSTM, <span class="math-inline" data-tex="b_f = 3"></span></td><td>5 of 5</td><td>5 of 5</td><td>5 of 5</td><td>5 of 5</td><td>1 of 5</td></tr>
  <tr><td>LSTM, <span class="math-inline" data-tex="b_f = 5"></span></td><td>5 of 5</td><td>5 of 5</td><td>5 of 5</td><td>5 of 5</td><td>2 of 5</td></tr>
</table></div>

<p>
  Up to 20 time steps everyone solves the task. At 30 the RNN still copes, while the LSTM with bias 1 copes in only 1 run of 5: gates without tuning do not help at all. At 50 time steps the RNN does not learn in any run, and the LSTMs with biases 3 and 5 learn in all five. At 100 time steps nobody learns reliably: in 3000 steps the RNN solves the task in 1 run of 5, and the LSTM with biases 1, 3 and 5 solves it in 0, 1 and 2 runs; in 8000 steps the RNN solves it in 2 and the LSTM with bias 3 in 2. The memory line removes the vanishing of the gradient at initialization, but at this distance that is not enough. This experiment does not show what else is missing (more steps, a larger <span class="math-inline" data-tex="H"></span> or other hyperparameters).
</p>

<p>
  Below are the training curves at length 50 for the first run. The RNN stays on the line <span class="math-inline" data-tex="\ln 2"></span> for the whole experiment: it never found the connection between the answer and the first token. The LSTM with bias 3 drops sharply almost to zero around step 1150.
</p>

<figure class="lstm-chart"><svg viewBox="0 0 680 420" role="img" aria-label="Training curves of the RNN and the LSTM on the memory task of length 50"><line x1="70" y1="360" x2="650" y2="360" class="ls-grid"/><text x="62" y="364" text-anchor="end" class="ls-tick">0.0</text><line x1="70" y1="280" x2="650" y2="280" class="ls-grid"/><text x="62" y="284" text-anchor="end" class="ls-tick">0.2</text><line x1="70" y1="200" x2="650" y2="200" class="ls-grid"/><text x="62" y="204" text-anchor="end" class="ls-tick">0.4</text><line x1="70" y1="120" x2="650" y2="120" class="ls-grid"/><text x="62" y="124" text-anchor="end" class="ls-tick">0.6</text><line x1="70" y1="40" x2="650" y2="40" class="ls-grid"/><text x="62" y="44" text-anchor="end" class="ls-tick">0.8</text><text x="70" y="380" text-anchor="middle" class="ls-tick">0</text><text x="166.67" y="380" text-anchor="middle" class="ls-tick">500</text><text x="263.33" y="380" text-anchor="middle" class="ls-tick">1000</text><text x="360" y="380" text-anchor="middle" class="ls-tick">1500</text><text x="456.67" y="380" text-anchor="middle" class="ls-tick">2000</text><text x="553.33" y="380" text-anchor="middle" class="ls-tick">2500</text><text x="650" y="380" text-anchor="middle" class="ls-tick">3000</text><line x1="70" y1="82.74" x2="650" y2="82.74" stroke="#5E5850" stroke-width="1.4" stroke-dasharray="6 5"/><text x="646" y="74.74" text-anchor="end" class="ls-tick">ln 2 = 0.693: random guessing</text><line x1="70" y1="360" x2="650" y2="360" class="ls-axis"/><line x1="70" y1="40" x2="70" y2="360" class="ls-axis"/><text x="650" y="404" text-anchor="end" class="ls-cap">training step</text><text x="70" y="26" class="ls-cap">batch loss, T = 50</text><path d="M70 84.78 L74.83 84.89 L79.67 83.89 L84.5 83.18 L89.33 83.08 L94.17 83.43 L99 83.19 L103.83 83.7 L108.67 83.51 L113.5 83.02 L118.33 83.35 L123.17 83.58 L128 83.92 L132.83 83.33 L137.67 83.25 L142.5 83.03 L147.33 83.23 L152.17 83.33 L157 83.51 L161.83 83.55 L166.67 82.66 L171.5 82.48 L176.33 82.59 L181.17 82.95 L186 83.12 L190.83 83.94 L195.67 84.17 L200.5 83.48 L205.33 82.46 L210.17 81.93 L215 81.44 L219.83 81.27 L224.67 81.71 L229.5 81.67 L234.33 81.55 L239.17 81.94 L244 82.48 L248.83 82.42 L253.67 81.98 L258.5 81.66 L263.33 82.08 L268.17 82.18 L273 83.26 L277.83 83.56 L282.67 83.19 L287.5 83.08 L292.33 82.65 L297.17 82.94 L302 82.2 L306.83 82.34 L311.67 82.23 L316.5 81.88 L321.33 82.55 L326.17 82.71 L331 82.8 L335.83 82.86 L340.67 82.73 L345.5 81.95 L350.33 82.17 L355.17 81.94 L360 82.28 L364.83 82.7 L369.67 82.71 L374.5 82.88 L379.33 82.73 L384.17 82.96 L389 82.53 L393.83 82.27 L398.67 81.89 L403.5 81.84 L408.33 82.18 L413.17 82.97 L418 83.58 L422.83 83.47 L427.67 83.16 L432.5 82.65 L437.33 82.23 L442.17 82.76 L447 83.06 L451.83 82.88 L456.67 83.47 L461.5 83.08 L466.33 83.77 L471.17 83.76 L476 83.11 L480.83 82.47 L485.67 81.83 L490.5 81.94 L495.33 82.57 L500.17 83.17 L505 83.21 L509.83 83.18 L514.67 82.56 L519.5 81.85 L524.33 81.8 L529.17 81.74 L534 81.95 L538.83 82.52 L543.67 82.47 L548.5 82.72 L553.33 83.37 L558.17 83.09 L563 83 L567.83 82.9 L572.67 82.09 L577.5 82.68 L582.33 82.65 L587.17 82.65 L592 82.69 L596.83 82.33 L601.67 82.21 L606.5 82.22 L611.33 82.4 L616.17 82.05 L621 82.85 L625.83 83.2 L630.67 82.96 L635.5 83.2 L640.33 82.05 L645.17 81.8" fill="none" stroke="#C30B0A" stroke-width="3" stroke-linejoin="round"/><path d="M70 67.23 L74.83 76.44 L79.67 78.96 L84.5 79.67 L89.33 84.45 L94.17 84.53 L99 84.14 L103.83 84.56 L108.67 83.78 L113.5 83.41 L118.33 83.62 L123.17 83.74 L128 84.17 L132.83 83.72 L137.67 83.27 L142.5 82.98 L147.33 83.13 L152.17 83.19 L157 83.62 L161.83 83.81 L166.67 82.9 L171.5 82.65 L176.33 82.46 L181.17 82.38 L186 82.67 L190.83 83.2 L195.67 83.25 L200.5 83.07 L205.33 82.25 L210.17 81.96 L215 81.77 L219.83 81.61 L224.67 82.06 L229.5 82.07 L234.33 82.07 L239.17 82.25 L244 82.61 L248.83 82.55 L253.67 82.41 L258.5 82.42 L263.33 82.66 L268.17 82.97 L273 83.68 L277.83 83.73 L282.67 83.48 L287.5 83.08 L292.33 82.63 L297.17 82.79 L302 82.26 L306.83 82.15 L311.67 82.16 L316.5 81.9 L321.33 82.35 L326.17 82.59 L331 82.7 L335.83 82.78 L340.67 82.68 L345.5 82.52 L350.33 82.64 L355.17 82.68 L360 82.98 L364.83 83.09 L369.67 83.1 L374.5 83.03 L379.33 82.87 L384.17 82.95 L389 82.48 L393.83 82.24 L398.67 81.81 L403.5 81.74 L408.33 82.1 L413.17 82.82 L418 83.5 L422.83 83.06 L427.67 83.03 L432.5 82.52 L437.33 82.22 L442.17 83.16 L447 83.17 L451.83 83.19 L456.67 83.55 L461.5 83.18 L466.33 83.79 L471.17 83.67 L476 83.23 L480.83 82.82 L485.67 81.99 L490.5 82.04 L495.33 82.6 L500.17 82.91 L505 83.11 L509.83 83.23 L514.67 82.78 L519.5 82.43 L524.33 82.46 L529.17 82.23 L534 82.19 L538.83 82.41 L543.67 82.35 L548.5 82.58 L553.33 83.23 L558.17 83.47 L563 83.49 L567.83 83.39 L572.67 82.66 L577.5 82.71 L582.33 82.63 L587.17 82.69 L592 82.72 L596.83 82.39 L601.67 82.31 L606.5 82.37 L611.33 82.5 L616.17 82.3 L621 82.62 L625.83 82.52 L630.67 82.17 L635.5 82.47 L640.33 82.28 L645.17 82.4" fill="none" stroke="#8FB3DC" stroke-width="3" stroke-linejoin="round"/><path d="M70 71.15 L74.83 78.3 L79.67 80.03 L84.5 80.16 L89.33 83.71 L94.17 83.43 L99 81.84 L103.83 82.51 L108.67 82.51 L113.5 82.37 L118.33 83.51 L123.17 83.78 L128 83.67 L132.83 83.25 L137.67 83.01 L142.5 82.65 L147.33 82.56 L152.17 82.64 L157 82.99 L161.83 82.96 L166.67 82.38 L171.5 81.62 L176.33 82.04 L181.17 82.63 L186 82.61 L190.83 84.03 L195.67 84.05 L200.5 83.27 L205.33 82.07 L210.17 81.55 L215 81.05 L219.83 80.76 L224.67 81.52 L229.5 81.39 L234.33 81.12 L239.17 81.64 L244 82.4 L248.83 82.41 L253.67 81.57 L258.5 81.1 L263.33 81.51 L268.17 81.44 L273 83.31 L277.83 83.71 L282.67 83.15 L287.5 109.58 L292.33 177.82 L297.17 246.98 L302 316.17 L306.83 359.06 L311.67 359.51 L316.5 359.61 L321.33 359.64 L326.17 359.68 L331 359.72 L335.83 359.75 L340.67 359.77 L345.5 359.79 L350.33 359.81 L355.17 359.83 L360 359.85 L364.83 359.86 L369.67 359.87 L374.5 359.87 L379.33 359.88 L384.17 359.88 L389 359.9 L393.83 359.9 L398.67 359.91 L403.5 359.91 L408.33 359.91 L413.17 359.92 L418 359.92 L422.83 359.92 L427.67 359.93 L432.5 359.93 L437.33 359.94 L442.17 359.94 L447 359.94 L451.83 359.94 L456.67 359.94 L461.5 359.95 L466.33 359.95 L471.17 359.95 L476 359.95 L480.83 359.95 L485.67 359.96 L490.5 359.96 L495.33 359.96 L500.17 359.96 L505 359.96 L509.83 359.96 L514.67 359.96 L519.5 359.97 L524.33 359.97 L529.17 359.97 L534 359.97 L538.83 359.97 L543.67 359.97 L548.5 359.97 L553.33 359.97 L558.17 359.97 L563 359.97 L567.83 359.97 L572.67 359.97 L577.5 359.97 L582.33 359.98 L587.17 359.98 L592 359.98 L596.83 359.98 L601.67 359.98 L606.5 359.98 L611.33 359.98 L616.17 359.98 L621 359.98 L625.83 359.98 L630.67 359.98 L635.5 359.98 L640.33 359.98 L645.17 359.98" fill="none" stroke="#3576C0" stroke-width="3" stroke-linejoin="round"/><rect x="430" y="220" width="22" height="5" fill="#C30B0A"/><foreignObject x="460" y="212" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>RNN</span></div></foreignObject><rect x="430" y="246" width="22" height="5" fill="#8FB3DC"/><foreignObject x="460" y="238" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>LSTM, <span data-tex="b_f=1"></span></span></div></foreignObject><rect x="430" y="272" width="22" height="5" fill="#3576C0"/><foreignObject x="460" y="264" width="200" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:14px;color:#111111;font-weight:400"><span>LSTM, <span data-tex="b_f=3"></span></span></div></foreignObject></svg></figure>

<p>
  The factor on the gradient explains why. For an RNN the factor per time step is roughly <span class="math-inline" data-tex="\gamma"></span>, the norm of the Jacobian, and for the LSTM memory it equals the forget gate value <span class="math-inline" data-tex="f"></span>. Move both. At <span class="math-inline" data-tex="\gamma = 0.9"></span> the signal drops to 1 % after 44 time steps, at <span class="math-inline" data-tex="f = 0.95"></span> after 90, at <span class="math-inline" data-tex="f = 0.99"></span> after 459. These numbers come about in different ways: <span class="math-inline" data-tex="\gamma"></span> is made up of weights and states and is not controlled directly, while <span class="math-inline" data-tex="f"></span> is computed by a separate trainable layer, and the network can set it close to one only where it needs to remember.
</p>

<div class="slider-stage" id="decayLive">
<div class="slider-grid">
<div class="stage-figure">
<svg id="dlSvg" viewBox="0 0 680 420" role="img" aria-label="The gradient factor after k time steps for an RNN and along the LSTM memory line"><line x1="70" y1="360" x2="650" y2="360" class="ls-grid"/><foreignObject x="22" y="348" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-6}"></div></foreignObject><line x1="70" y1="320" x2="650" y2="320" class="ls-grid"/><foreignObject x="22" y="308" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-5}"></div></foreignObject><line x1="70" y1="280" x2="650" y2="280" class="ls-grid"/><foreignObject x="22" y="268" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-4}"></div></foreignObject><line x1="70" y1="240" x2="650" y2="240" class="ls-grid"/><foreignObject x="22" y="228" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-3}"></div></foreignObject><line x1="70" y1="200" x2="650" y2="200" class="ls-grid"/><foreignObject x="22" y="188" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-2}"></div></foreignObject><line x1="70" y1="160" x2="650" y2="160" class="ls-grid"/><foreignObject x="22" y="148" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-1}"></div></foreignObject><line x1="70" y1="120" x2="650" y2="120" class="ls-grid"/><foreignObject x="22" y="108" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="1"></div></foreignObject><line x1="70" y1="80" x2="650" y2="80" class="ls-grid"/><foreignObject x="22" y="68" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10"></div></foreignObject><line x1="70" y1="40" x2="650" y2="40" class="ls-grid"/><foreignObject x="22" y="28" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{2}"></div></foreignObject><text x="70" y="380" text-anchor="middle" class="ls-tick">0</text><text x="186" y="380" text-anchor="middle" class="ls-tick">20</text><text x="302" y="380" text-anchor="middle" class="ls-tick">40</text><text x="418" y="380" text-anchor="middle" class="ls-tick">60</text><text x="534" y="380" text-anchor="middle" class="ls-tick">80</text><text x="650" y="380" text-anchor="middle" class="ls-tick">100</text><line x1="70" y1="360" x2="650" y2="360" class="ls-axis"/><line x1="70" y1="40" x2="70" y2="360" class="ls-axis"/><text x="650" y="404" text-anchor="end" class="ls-cap">time steps back, k</text><text x="70" y="26" text-anchor="start" class="ls-cap">how many times the gradient changed</text><path id="dlR" fill="none" stroke="#C30B0A" stroke-width="3.5" stroke-linecap="round"/><path id="dlB" fill="none" stroke="#3576C0" stroke-width="3.5" stroke-linecap="round"/><foreignObject x="480" y="53" width="180" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#A30908;font-weight:800"><span>RNN: <span data-tex="\gamma^k"></span></span></div></foreignObject><foreignObject x="480" y="79" width="180" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#2A5E9B;font-weight:800"><span>LSTM memory: <span data-tex="f^k"></span></span></div></foreignObject></svg>
</div>
<div class="slider-panel">
<label class="range-label" for="dlG">gain of an RNN time step, <span style="text-transform:none">γ</span></label>
<input id="dlG" type="range" min="0.5" max="1.1" step="0.01" value="0.9">
<div id="dlGv" class="live-number small" style="color:#C30B0A">0.90</div>
<div id="dlGk" class="live-caption"></div>
<label class="range-label" for="dlF">forget gate, <span style="text-transform:none">f</span></label>
<input id="dlF" type="range" min="0.5" max="0.999" step="0.001" value="0.95">
<div id="dlFv" class="live-number small">0.950</div>
<div id="dlFk" class="live-caption"></div>
</div>
</div>
</div>
<p class="stage-hint">The red curve shows the gradient factor for an RNN, the blue one along the LSTM memory line. The scale is logarithmic: each grid cell is a factor of ten.</p>
<script>
(function () {
  var g = document.getElementById('dlG'), fr = document.getElementById('dlF');
  if (!g) return;
  function X(k) { return 70 + k / 100 * 580; }
  function Y(v) { var e = Math.log10(v); e = Math.max(-6.3, Math.min(2.3, e)); return 360 - (e + 6) / 8 * 320; }
  function curve(q) { var d = ''; for (var k = 0; k <= 100; k++) { var v = Math.pow(q, k); d += (k ? 'L' : 'M') + X(k).toFixed(1) + ' ' + Y(v).toFixed(1) + ' '; if (v < 1e-6 || v > 200) break; } return d; }
  function steps(q) { if (q >= 1) return Infinity; return Math.ceil(Math.log(0.01) / Math.log(q)); }
  function fmt(v, d) { return v.toFixed(d).replace('.', '.'); }
  function say(n) { if (!isFinite(n)) return 'does not vanish: at γ ≥ 1 the gradient grows or stays the same'; return 'the signal drops to 1 % after <b>' + n + '</b> ' + (n % 10 === 1 && n % 100 !== 11 ? 'time step' : (n % 10 >= 2 && n % 10 <= 4 && (n % 100 < 12 || n % 100 > 14) ? 'time steps' : 'time steps')); }
  function draw() {
    var a = +g.value, b = +fr.value;
    document.getElementById('dlR').setAttribute('d', curve(a));
    document.getElementById('dlB').setAttribute('d', curve(b));
    document.getElementById('dlGv').textContent = fmt(a, 2);
    document.getElementById('dlFv').textContent = fmt(b, 3);
    document.getElementById('dlGk').innerHTML = a > 1 ? 'over 100 time steps it grows by a factor of <b>' + Math.round(Math.pow(a, 100)) + '</b>: an explosion' : say(steps(a));
    document.getElementById('dlFk').innerHTML = say(steps(b));
  }
  g.addEventListener('input', draw); fr.addEventListener('input', draw); draw();
})();
</script>

## Part 2. The second line: a memory updated by addition

<p>
  We build an LSTM from an RNN cell one piece at a time. Each piece solves a specific problem of the previous version.
</p>

<div class="stage" id="stageMorph" tabindex="0">
  <div class="stage-figure">
<svg id="lsM" viewBox="0 0 960 404" role="img" aria-label="From an RNN cell to an LSTM cell: the memory line and three gates"><style>#lsM { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="lsM-g" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#5E5850"/></marker><marker id="lsM-b" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#3576C0"/></marker><marker id="lsM-r" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#C30B0A"/></marker><marker id="lsM-y" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#C29E08"/></marker><marker id="lsM-n" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#73B222"/></marker></defs>
<g data-key="cell"><rect x="130" y="24" width="600" height="330" rx="18" fill="#F0FAF0" stroke="#73B222" stroke-width="2"/><text x="148" y="344" font-size="12.5" fill="#5A8C1C" text-anchor="start" font-weight="700" letter-spacing="0.06em">CELL, TIME STEP t</text></g>
<g data-key="cline"><path d="M 24 58 L 936 58" fill="none" stroke="#3576C0" stroke-width="4.5" marker-end="url(#lsM-b)" stroke-linejoin="round"/><foreignObject x="27" y="17" width="90" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:21px;color:#2A5E9B" data-tex="c_{t-1}"></div></foreignObject><foreignObject x="856" y="17" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:21px;color:#2A5E9B" data-tex="c_t"></div></foreignObject></g>
<g data-key="hin"><path d="M 24 300 L 598 300" fill="none" stroke="#5E5850" stroke-width="2.6" stroke-linejoin="round"/><path d="M 180 388 L 180 307" fill="none" stroke="#5E5850" stroke-width="2.6" marker-end="url(#lsM-g)" stroke-linejoin="round"/><circle cx="180" cy="300" r="5" fill="#5E5850" stroke="#5E5850" stroke-width="1"/><foreignObject x="27" y="261" width="90" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:21px;color:#111111" data-tex="h_{t-1}"></div></foreignObject><foreignObject x="130" y="363" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:21px;color:#111111" data-tex="x_t"></div></foreignObject><path d="M 255 300 L 255 258.0" fill="none" stroke="#5E5850" stroke-width="2.2" marker-end="url(#lsM-g)" stroke-linejoin="round"/><circle cx="255" cy="300" r="4.5" fill="#5E5850" stroke="#5E5850" stroke-width="1"/><path d="M 368 300 L 368 258.0" fill="none" stroke="#5E5850" stroke-width="2.2" marker-end="url(#lsM-g)" stroke-linejoin="round"/><circle cx="368" cy="300" r="4.5" fill="#5E5850" stroke="#5E5850" stroke-width="1"/><path d="M 478 300 L 478 258.0" fill="none" stroke="#5E5850" stroke-width="2.2" marker-end="url(#lsM-g)" stroke-linejoin="round"/><circle cx="478" cy="300" r="4.5" fill="#5E5850" stroke="#5E5850" stroke-width="1"/><path d="M 598 300 L 598 258.0" fill="none" stroke="#5E5850" stroke-width="2.2" marker-end="url(#lsM-g)" stroke-linejoin="round"/><circle cx="598" cy="300" r="4.5" fill="#5E5850" stroke="#5E5850" stroke-width="1"/></g>
<g data-key="forget"><rect x="207" y="191" width="96" height="62" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="225" y="196" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:24px;color:#8C7106" data-tex="f"></div></foreignObject><foreignObject x="220" y="228" width="70" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#5E5850" data-tex="\sigma"></div></foreignObject><path d="M 255 191.0 L 255 77" fill="none" stroke="#C29E08" stroke-width="2.6" marker-end="url(#lsM-y)" stroke-linejoin="round"/><circle cx="255" cy="58" r="17" fill="#F0F6FC" stroke="#3576C0" stroke-width="2"/><text x="255" y="64" font-size="19" fill="#3576C0" text-anchor="middle" font-weight="700">×</text></g>
<g data-key="cand"><rect x="430" y="191" width="96" height="62" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="448" y="196" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:24px;color:#8C7106" data-tex="g"></div></foreignObject><foreignObject x="443" y="228" width="70" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#5E5850" data-tex="\tanh"></div></foreignObject><path d="M 478 191.0 L 478 159" fill="none" stroke="#C29E08" stroke-width="2.6" marker-end="url(#lsM-y)" stroke-linejoin="round"/><path d="M 478 123 L 478 77" fill="none" stroke="#3576C0" stroke-width="2.8" marker-end="url(#lsM-b)" stroke-linejoin="round"/></g>
<g data-key="input"><rect x="320" y="191" width="96" height="62" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="338" y="196" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:24px;color:#8C7106" data-tex="i"></div></foreignObject><foreignObject x="333" y="228" width="70" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#5E5850" data-tex="\sigma"></div></foreignObject><path d="M 368 191.0 L 368 140 L 459 140" fill="none" stroke="#C29E08" stroke-width="2.6" marker-end="url(#lsM-y)" stroke-linejoin="round"/><circle cx="478" cy="140" r="17" fill="#F0F6FC" stroke="#3576C0" stroke-width="2"/><text x="478" y="146" font-size="19" fill="#3576C0" text-anchor="middle" font-weight="700">×</text></g>
<g data-key="plus"><circle cx="478" cy="58" r="17" fill="#F0F6FC" stroke="#3576C0" stroke-width="2"/><text x="478" y="64" font-size="19" fill="#3576C0" text-anchor="middle" font-weight="700">+</text></g>
<g data-key="tanhc"><path d="M 672 58 L 672 121" fill="none" stroke="#3576C0" stroke-width="2.6" marker-end="url(#lsM-b)" stroke-linejoin="round"/><rect x="636" y="122" width="72" height="36" rx="18" fill="#F0F6FC" stroke="#3576C0" stroke-width="2.2"/><text x="672" y="146" font-size="16" fill="#2A5E9B" text-anchor="middle" font-weight="700">tanh</text><path d="M 672 158 L 672 203" fill="none" stroke="#3576C0" stroke-width="2.6" marker-end="url(#lsM-b)" stroke-linejoin="round"/></g>
<g data-key="ogate"><rect x="550" y="191" width="96" height="62" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="568" y="196" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:24px;color:#8C7106" data-tex="o"></div></foreignObject><foreignObject x="563" y="228" width="70" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#5E5850" data-tex="\sigma"></div></foreignObject><path d="M 646.0 222 L 653 222" fill="none" stroke="#C29E08" stroke-width="2.6" marker-end="url(#lsM-y)" stroke-linejoin="round"/><circle cx="672" cy="222" r="17" fill="#F0F6FC" stroke="#3576C0" stroke-width="2"/><text x="672" y="228" font-size="19" fill="#3576C0" text-anchor="middle" font-weight="700">×</text></g>
<g data-key="hout"><path d="M 672 239 L 672 332 L 936 332" fill="none" stroke="#73B222" stroke-width="3.4" marker-end="url(#lsM-n)" stroke-linejoin="round"/><path d="M 852 332 L 852 196" fill="none" stroke="#73B222" stroke-width="2.6" marker-end="url(#lsM-n)" stroke-linejoin="round"/><foreignObject x="860" y="339" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:21px;color:#5A8C1C" data-tex="h_t"></div></foreignObject></g>
<g data-key="yout"><rect x="752" y="104" width="184" height="90" rx="12" fill="#FFFFFF" stroke="#73B222" stroke-width="2"/><text x="844" y="136" font-size="15" fill="#111111" text-anchor="middle" font-weight="400">output layer</text><text x="844" y="158" font-size="15" fill="#111111" text-anchor="middle" font-weight="400">and softmax</text><foreignObject x="814" y="167" width="60" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5A8C1C" data-tex="\hat y_t"></div></foreignObject></g>
<g data-key="rnnpath" data-only="1"><path d="M 526.0 222 L 533 222 L 533 332 L 936 332" fill="none" stroke="#73B222" stroke-width="3.4" marker-end="url(#lsM-n)" stroke-linejoin="round"/><foreignObject x="860" y="339" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:21px;color:#5A8C1C" data-tex="h_t"></div></foreignObject></g>
<g data-key="redpath" data-only="1"><path d="M 24 300 L 478 300 L 478 255.0" fill="none" stroke="#C30B0A" stroke-width="5" stroke-linejoin="round"/><path d="M 526.0 222 L 533 222 L 533 332 L 936 332" fill="none" stroke="#C30B0A" stroke-width="5" stroke-linejoin="round"/><foreignObject x="548" y="369" width="380" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#A30908;font-weight:700"><span>every time step: times <span data-tex="W_{hh}"></span> and tanh</span></div></foreignObject></g>
<g data-key="cpath" data-only="1"><path d="M 24 58 L 936 58" fill="none" stroke="#3576C0" stroke-width="10" stroke-linejoin="round"/><text x="480" y="102" font-size="15" fill="#2A5E9B" text-anchor="start" font-weight="700">there is no weight matrix on this line</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="cell hin cand rnnpath" data-focus="cand">
      <div class="step-kicker">Step 1 · RNN cell</div>
      <h4>We start with an ordinary RNN cell</h4>
      <div class="math-display" data-tex="h_t=\tanh\left(x_tW_{xh}+h_{t-1}W_{hh}+b_h\right)"></div><p>Here is an RNN cell in the same layout that the LSTM will have later. The block <span class="math-inline" data-tex="g"></span> is the whole old cell: concatenation of the input and the memory, multiplication by the matrices, and <span class="math-inline" data-tex="\tanh"></span>. Its result becomes the new state <span class="math-inline" data-tex="h_t"></span>. The other parts are pale for now: we will add them one by one.</p>
    </div>
    <div class="step-panel" data-on="cell hin cand rnnpath redpath" data-focus="redpath">
      <div class="step-kicker">Step 2 · where the gradient is lost</div>
      <h4>The memory path goes through a matrix</h4>
      <div class="math-display" data-tex="dh_{t-1}=\left(dh_t\odot\left(1-h_t^2\right)\right)W_{hh}^{\top}"></div><p>The red path shows how the memory passes from one time step to the next. The state <span class="math-inline" data-tex="h_{t-1}"></span> enters the concatenation, is multiplied by <span class="math-inline" data-tex="W_{hh}"></span>, passes through <span class="math-inline" data-tex="\tanh"></span> and becomes <span class="math-inline" data-tex="h_t"></span>. In the backward pass the gradient takes the same path: at every time step it is multiplied by <span class="math-inline" data-tex="W_{hh}^{\top}"></span> and by <span class="math-inline" data-tex="1-h^2"></span>. These factors are usually less than one, and over 20–30 time steps the signal falls by a factor of millions (Part 5 of the RNN article).</p>
    </div>
    <div class="step-panel" data-on="cell hin cline cand plus tanhc hout" data-focus="cline plus">
      <div class="step-kicker">Step 3 · second line</div>
      <h4>Add a memory that is updated by addition</h4>
      <div class="math-display" data-tex="\begin{gathered}c_t=c_{t-1}+g_t,\qquad h_t=\tanh(c_t)\\g_t=\tanh\left(x_tW_{xg}+h_{t-1}W_{hg}+b_g\right)\end{gathered}"></div><p>Run a second line through the cell, a vector <span class="math-inline" data-tex="c_t"></span> of the same length <span class="math-inline" data-tex="H"></span>. The cell does not overwrite it but adds the result of the old cell to it: <span class="math-inline" data-tex="c_t = c_{t-1} + g_t"></span>. The derivative of the sum with respect to <span class="math-inline" data-tex="c_{t-1}"></span> is one, so the gradient goes back along this line without weakening. For now the output is <span class="math-inline" data-tex="h_t = \tanh(c_t)"></span>.</p><p>This memory has a drawback: it only accumulates. After a hundred time steps <span class="math-inline" data-tex="c"></span> holds the sum of a hundred vectors, and there is no way to erase the old content.</p>
    </div>
    <div class="step-panel" data-on="cell hin cline cand plus tanhc hout forget" data-focus="forget">
      <div class="step-kicker">Step 4 · forget gate</div>
      <h4>Each memory coordinate can be weakened</h4>
      <div class="math-display" data-tex="\begin{gathered}c_t=f_t\odot c_{t-1}+g_t\\f_t=\sigma\left(x_tW_{xf}+h_{t-1}W_{hf}+b_f\right)\end{gathered}"></div><p>Before the addition, multiply the old memory elementwise by a vector <span class="math-inline" data-tex="f_t"></span>. It is computed by its own small layer with a sigmoid, so each coordinate of <span class="math-inline" data-tex="f_t"></span> lies between 0 and 1. One keeps the memory coordinate as is, zero erases it, 0.5 halves it. The layer sees the current token and the previous output, so the decision “what to forget” depends on the context.</p>
    </div>
    <div class="step-panel" data-on="cell hin cline cand plus tanhc hout forget input" data-focus="input">
      <div class="step-kicker">Step 5 · input gate</div>
      <h4>Writing is metered too</h4>
      <div class="math-display" data-tex="\begin{gathered}c_t=f_t\odot c_{t-1}+i_t\odot g_t\\i_t=\sigma\left(x_tW_{xi}+h_{t-1}W_{hi}+b_i\right)\end{gathered}"></div><p>The candidate <span class="math-inline" data-tex="g_t"></span> decides <em>what</em> to write: it is a vector of values from −1 to 1. A second sigmoid layer <span class="math-inline" data-tex="i_t"></span> decides <em>how much</em> of it to write into each coordinate. Their product <span class="math-inline" data-tex="i_t \odot g_t"></span> is what gets added to the memory. If <span class="math-inline" data-tex="i_t \approx 0"></span>, the token does not change the memory at all, for example when it is noise that should be skipped.</p>
    </div>
    <div class="step-panel" data-on="cell hin cline cand plus tanhc hout forget input ogate" data-focus="ogate tanhc">
      <div class="step-kicker">Step 6 · output gate</div>
      <h4>Only part of the memory goes out</h4>
      <div class="math-display" data-tex="\begin{gathered}h_t=o_t\odot\tanh(c_t)\\o_t=\sigma\left(x_tW_{xo}+h_{t-1}W_{ho}+b_o\right)\end{gathered}"></div><p>The third gate <span class="math-inline" data-tex="o_t"></span> is multiplied by <span class="math-inline" data-tex="\tanh(c_t)"></span>. <span class="math-inline" data-tex="\tanh"></span> brings the memory values back into the range <span class="math-inline" data-tex="(-1;\,1)"></span>: <span class="math-inline" data-tex="c_t"></span> itself is not bounded and can accumulate to 3 or to −5. And <span class="math-inline" data-tex="o_t"></span> selects which memory coordinates the output layer and the next time step need right now. The memory can hold a feature that will be needed only 40 tokens later and not output it until then.</p>
    </div>
    <div class="step-panel" data-on="cell hin cline cand plus tanhc hout forget input ogate yout" data-focus="hout cline">
      <div class="step-kicker">Step 7 · the whole cell</div>
      <h4>Two vectors go to the next time step</h4>
      <div class="math-display" data-tex="(c_{t-1},\,h_{t-1},\,x_t)\;\longrightarrow\;(c_t,\,h_t),\qquad z_t=h_tW_{hy}+b_y"></div><p>The cell is complete: four layers (three gates and the candidate) look at the same input <span class="math-inline" data-tex="[x_t, h_{t-1}]"></span>, and two elementwise multiplications and one addition combine their results. <span class="math-inline" data-tex="c_t"></span> and <span class="math-inline" data-tex="h_t"></span> are passed between time steps. The output layer, softmax and cross-entropy stay the same as in the RNN: they look only at <span class="math-inline" data-tex="h_t"></span>.</p>
    </div>
    <div class="step-panel" data-on="cell hin cline cand plus tanhc hout forget input ogate yout cpath" data-focus="cline">
      <div class="step-kicker">Step 8 · what this is for</div>
      <h4>The gradient along the memory is multiplied only by <span class="math-inline" data-tex="f"></span></h4>
      <div class="math-display" data-tex="c_t=f_t\odot c_{t-1}+\ldots\quad\Rightarrow\quad dc_{t-1}=dc_t\odot f_t+\ldots"></div><p>Look at the way back along the upper line. From <span class="math-inline" data-tex="c_t = f_t \odot c_{t-1} + i_t\odot g_t"></span> it follows that the gradient with respect to <span class="math-inline" data-tex="c_{t-1}"></span> gets the term <span class="math-inline" data-tex="dc_t \odot f_t"></span>. There is no weight matrix on this path and no derivative of <span class="math-inline" data-tex="\tanh"></span> either. If the network learns to keep <span class="math-inline" data-tex="f_t \approx 1"></span> in the needed coordinate, the gradient reaches the beginning of the sequence almost without loss. The dots in the formula stand for the paths through the gates and <span class="math-inline" data-tex="h"></span>; they vanish just as in an RNN, but this path remains.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Switch steps with the buttons or the ← → keys when the scene is in focus.</p>

<p>
  The whole cell in six lines. All four layers get the same input <span class="math-inline" data-tex="x_t"></span> and the previous output <span class="math-inline" data-tex="h_{t-1}"></span>; each has its own matrices, <span class="math-inline" data-tex="W_{x\cdot}"></span> of size <span class="math-inline" data-tex="[E\times H]"></span> and <span class="math-inline" data-tex="W_{h\cdot}"></span> of size <span class="math-inline" data-tex="[H\times H]"></span>, and its own bias.
</p>

<div class="math-display" data-tex="\begin{aligned}
f_t&=\sigma\left(x_tW_{xf}+h_{t-1}W_{hf}+b_f\right)&&\text{forget gate}\\
i_t&=\sigma\left(x_tW_{xi}+h_{t-1}W_{hi}+b_i\right)&&\text{input gate}\\
g_t&=\tanh\left(x_tW_{xg}+h_{t-1}W_{hg}+b_g\right)&&\text{candidate}\\
o_t&=\sigma\left(x_tW_{xo}+h_{t-1}W_{ho}+b_o\right)&&\text{output gate}\\
c_t&=f_t\odot c_{t-1}+i_t\odot g_t&&\text{memory}\\
h_t&=o_t\odot\tanh(c_t)&&\text{output}
\end{aligned}"></div>

<div class="lstm-table"><table class="shape-table">
  <tr><th>symbol</th><th>what it is</th><th>range</th><th>shape</th></tr>
  <tr><td><span class="math-inline" data-tex="f_t, i_t, o_t"></span></td><td>gates: the share to let through</td><td><span class="math-inline" data-tex="(0;\,1)"></span></td><td><span class="math-inline" data-tex="[B\times H]"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="g_t"></span></td><td>candidate for writing, the former RNN cell</td><td><span class="math-inline" data-tex="(-1;\,1)"></span></td><td><span class="math-inline" data-tex="[B\times H]"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="c_t"></span></td><td>memory (cell state), only between cells</td><td>unbounded</td><td><span class="math-inline" data-tex="[B\times H]"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="h_t"></span></td><td>output: to the output layer and next time step</td><td><span class="math-inline" data-tex="(-1;\,1)"></span></td><td><span class="math-inline" data-tex="[B\times H]"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="\odot"></span></td><td>elementwise product</td><td></td><td></td></tr>
</table></div>

<div class="callout-blue">
  <strong>About the notation.</strong> Vectors are written as rows and weights multiply from the right: <span class="math-inline" data-tex="x_tW_{xf}"></span>, as in the RNN article. The literature often uses columns and <span class="math-inline" data-tex="W_f[h_{t-1}, x_t]"></span>: it is the same formula, only transposed. The candidate is written there as <span class="math-inline" data-tex="\tilde c_t"></span>; we write <span class="math-inline" data-tex="g_t"></span>, as in PyTorch.
</div>

## Part 3. The gates one by one: the first time step in numbers

<p>
  A gate is an ordinary fully connected layer with a sigmoid at the output. The sigmoid is what makes the layer a gate: its values lie between 0 and 1 and can be read as the share to let through.
</p>

<div class="callout-blue">
<p><strong>Reference: the sigmoid</strong></p>
<p>
  <span class="math-inline" data-tex="\sigma(a) = \dfrac{1}{1+e^{-a}}"></span>. At <span class="math-inline" data-tex="a = 0"></span> we get <span class="math-inline" data-tex="1/2"></span>. For large positive <span class="math-inline" data-tex="a"></span> the term <span class="math-inline" data-tex="e^{-a}"></span> is almost zero and <span class="math-inline" data-tex="\sigma \to 1"></span>; for large negative values <span class="math-inline" data-tex="e^{-a}"></span> is huge and <span class="math-inline" data-tex="\sigma \to 0"></span>. So the output of a sigmoid always lies between 0 and 1 and can serve as a share: how much to let through. The derivative is expressed through the value itself: <span class="math-inline" data-tex="\sigma'(a) = \sigma(a)\,(1-\sigma(a))"></span>. It is at most <span class="math-inline" data-tex="0.25"></span>: this is the maximum at <span class="math-inline" data-tex="a = 0"></span>.
</p>
</div>

<p>
  Move the pre-activation. The green curve shows the gate value, the yellow one shows the derivative. We will need it in the backward pass: a gradient that goes through a gate is multiplied by <span class="math-inline" data-tex="\sigma(1-\sigma)"></span>, and the closer the gate is to 0 or 1, the smaller this factor.
</p>

<div class="slider-stage" id="sigStage">
<div class="slider-grid">
<div class="stage-figure">
<svg id="sgSvg" viewBox="0 0 680 420" role="img" aria-label="The sigmoid and its derivative"><line x1="70" y1="60" x2="650" y2="60" class="ls-grid"/><text x="62" y="64" text-anchor="end" class="ls-tick">1</text><line x1="70" y1="210" x2="650" y2="210" class="ls-grid"/><text x="62" y="214" text-anchor="end" class="ls-tick">0.5</text><line x1="70" y1="285" x2="650" y2="285" class="ls-grid"/><text x="62" y="289" text-anchor="end" class="ls-tick">0.25</text><line x1="70" y1="360" x2="650" y2="360" class="ls-grid"/><text x="62" y="364" text-anchor="end" class="ls-tick">0</text><text x="70" y="380" text-anchor="middle" class="ls-tick">-6</text><text x="215" y="380" text-anchor="middle" class="ls-tick">-3</text><text x="360" y="380" text-anchor="middle" class="ls-tick">0</text><text x="505" y="380" text-anchor="middle" class="ls-tick">3</text><text x="650" y="380" text-anchor="middle" class="ls-tick">6</text><line x1="70" y1="360" x2="650" y2="360" class="ls-axis"/><line x1="360" y1="40" x2="360" y2="360" class="ls-axis"/><text x="650" y="404" text-anchor="end" class="ls-cap">pre-activation a</text><path id="sgC" fill="none" stroke="#73B222" stroke-width="4" stroke-linecap="round"/><path id="sgD" fill="none" stroke="#C29E08" stroke-width="3.5" stroke-dasharray="9 5" stroke-linecap="round"/><line id="sgGuide" stroke="#3576C0" stroke-width="2" stroke-dasharray="5 5"/><circle id="sgDot" r="9" fill="#3576C0" stroke="#fff" stroke-width="3"/><circle id="sgDotD" r="7" fill="#C29E08" stroke="#fff" stroke-width="3"/><foreignObject x="90" y="56" width="200" height="40"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#5A8C1C" data-tex="\sigma(a)=\frac{1}{1+e^{-a}}"></div></foreignObject><foreignObject x="90" y="99" width="260" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#8C7106;font-weight:800"><span>derivative <span data-tex="\sigma(1-\sigma)"></span></span></div></foreignObject></svg>
</div>
<div class="slider-panel">
<label class="range-label" for="sgA">pre-activation a</label>
<input id="sgA" type="range" min="-6" max="6" step="0.05" value="1.2">
<div id="sgAv" class="live-number small">1.20</div>
<div class="live-caption">sum of the token, memory and bias contributions</div>
<div id="sgS" class="live-number" style="color:#5A8C1C">0.7685</div>
<div class="live-caption">gate value σ(a): the share that passes</div>
<div id="sgDv" class="live-number small" style="color:#8C7106">0.1779</div>
<div class="live-caption">derivative σ(1 − σ), at most 0.25</div>
</div>
</div>
</div>
<p class="stage-hint">The starting value 1.2 comes from the example: it is the pre-activation of the first coordinate of the forget gate at the first time step.</p>
<script>
(function () {
  var r = document.getElementById('sgA'); if (!r) return;
  function X(a) { return 70 + (a + 6) / 12 * 580; } function Y(v) { return 360 - v * 300; }
  function s(a) { return 1 / (1 + Math.exp(-a)); }
  var c = '', d = '';
  for (var i = 0; i <= 240; i++) { var a = -6 + i * 0.05; c += (i ? 'L' : 'M') + X(a).toFixed(1) + ' ' + Y(s(a)).toFixed(1) + ' '; d += (i ? 'L' : 'M') + X(a).toFixed(1) + ' ' + Y(s(a) * (1 - s(a))).toFixed(1) + ' '; }
  document.getElementById('sgC').setAttribute('d', c); document.getElementById('sgD').setAttribute('d', d);
  function fmt(v, k) { return v.toFixed(k).replace('.', '.').replace('-', '−'); }
  function draw() {
    var a = +r.value, v = s(a), dv = v * (1 - v), x = X(a);
    var dot = document.getElementById('sgDot'), dd = document.getElementById('sgDotD'), gl = document.getElementById('sgGuide');
    dot.setAttribute('cx', x); dot.setAttribute('cy', Y(v)); dd.setAttribute('cx', x); dd.setAttribute('cy', Y(dv));
    gl.setAttribute('x1', x); gl.setAttribute('x2', x); gl.setAttribute('y1', 360); gl.setAttribute('y2', Y(v));
    document.getElementById('sgAv').textContent = fmt(a, 2);
    document.getElementById('sgS').textContent = fmt(v, 4);
    document.getElementById('sgDv').textContent = fmt(dv, 4);
  }
  r.addEventListener('input', draw); draw();
})();
</script>

<div class="callout-blue">
<p><strong>Reference: the elementwise product ⊙</strong></p>
<p>
  The notation <span class="math-inline" data-tex="u \odot v"></span> means that two vectors of the same length are multiplied coordinate by coordinate: <span class="math-inline" data-tex="(0.5;\,2) \odot (4;\,0.1) = (2;\,0.2)"></span>. This is not a dot product (its result is a single number) and not a matrix multiplication. When the gate <span class="math-inline" data-tex="f = (1;\,0)"></span> is multiplied by the memory <span class="math-inline" data-tex="c = (0.7;\,-0.3)"></span>, the first coordinate is kept and the second becomes zero: <span class="math-inline" data-tex="(0.7;\,0)"></span>.
</p>
</div>

<p>
  Now we go through the cell at the first time step of our sentence. The gate weights were chosen by hand, small numbers with one decimal place; all of them are in the code of Part 8.
</p>

<div class="stage" id="stageGates" tabindex="0">
  <div class="stage-figure">
<svg id="lsG" viewBox="0 0 960 404" role="img" aria-label="An LSTM cell at the first time step"><style>#lsG { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="lsG-g" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#5E5850"/></marker><marker id="lsG-b" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#3576C0"/></marker><marker id="lsG-r" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#C30B0A"/></marker><marker id="lsG-y" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#C29E08"/></marker><marker id="lsG-n" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#73B222"/></marker></defs>
<g data-key="cell"><rect x="130" y="24" width="600" height="330" rx="18" fill="#F0FAF0" stroke="#73B222" stroke-width="2"/><text x="148" y="344" font-size="12.5" fill="#5A8C1C" text-anchor="start" font-weight="700" letter-spacing="0.06em">TIME STEP t = 1, INPUT ⟨BOS⟩</text></g>
<g data-key="cline"><path d="M 24 58 L 936 58" fill="none" stroke="#3576C0" stroke-width="4.5" marker-end="url(#lsG-b)" stroke-linejoin="round"/><foreignObject x="27" y="17" width="90" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:21px;color:#2A5E9B" data-tex="c_{t-1}"></div></foreignObject><foreignObject x="856" y="17" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:21px;color:#2A5E9B" data-tex="c_t"></div></foreignObject></g>
<g data-key="hin"><path d="M 24 300 L 598 300" fill="none" stroke="#5E5850" stroke-width="2.6" stroke-linejoin="round"/><path d="M 180 388 L 180 307" fill="none" stroke="#5E5850" stroke-width="2.6" marker-end="url(#lsG-g)" stroke-linejoin="round"/><circle cx="180" cy="300" r="5" fill="#5E5850" stroke="#5E5850" stroke-width="1"/><foreignObject x="27" y="261" width="90" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:21px;color:#111111" data-tex="h_{t-1}"></div></foreignObject><foreignObject x="130" y="363" width="40" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:21px;color:#111111" data-tex="x_t"></div></foreignObject><path d="M 255 300 L 255 258.0" fill="none" stroke="#5E5850" stroke-width="2.2" marker-end="url(#lsG-g)" stroke-linejoin="round"/><circle cx="255" cy="300" r="4.5" fill="#5E5850" stroke="#5E5850" stroke-width="1"/><path d="M 368 300 L 368 258.0" fill="none" stroke="#5E5850" stroke-width="2.2" marker-end="url(#lsG-g)" stroke-linejoin="round"/><circle cx="368" cy="300" r="4.5" fill="#5E5850" stroke="#5E5850" stroke-width="1"/><path d="M 478 300 L 478 258.0" fill="none" stroke="#5E5850" stroke-width="2.2" marker-end="url(#lsG-g)" stroke-linejoin="round"/><circle cx="478" cy="300" r="4.5" fill="#5E5850" stroke="#5E5850" stroke-width="1"/><path d="M 598 300 L 598 258.0" fill="none" stroke="#5E5850" stroke-width="2.2" marker-end="url(#lsG-g)" stroke-linejoin="round"/><circle cx="598" cy="300" r="4.5" fill="#5E5850" stroke="#5E5850" stroke-width="1"/></g>
<g data-key="forget"><rect x="207" y="191" width="96" height="62" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="225" y="196" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:24px;color:#8C7106" data-tex="f"></div></foreignObject><foreignObject x="220" y="228" width="70" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#5E5850" data-tex="\sigma"></div></foreignObject><path d="M 255 191.0 L 255 77" fill="none" stroke="#C29E08" stroke-width="2.6" marker-end="url(#lsG-y)" stroke-linejoin="round"/><circle cx="255" cy="58" r="17" fill="#F0F6FC" stroke="#3576C0" stroke-width="2"/><text x="255" y="64" font-size="19" fill="#3576C0" text-anchor="middle" font-weight="700">×</text></g>
<g data-key="cand"><rect x="430" y="191" width="96" height="62" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="448" y="196" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:24px;color:#8C7106" data-tex="g"></div></foreignObject><foreignObject x="443" y="228" width="70" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#5E5850" data-tex="\tanh"></div></foreignObject><path d="M 478 191.0 L 478 159" fill="none" stroke="#C29E08" stroke-width="2.6" marker-end="url(#lsG-y)" stroke-linejoin="round"/><path d="M 478 123 L 478 77" fill="none" stroke="#3576C0" stroke-width="2.8" marker-end="url(#lsG-b)" stroke-linejoin="round"/></g>
<g data-key="input"><rect x="320" y="191" width="96" height="62" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="338" y="196" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:24px;color:#8C7106" data-tex="i"></div></foreignObject><foreignObject x="333" y="228" width="70" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#5E5850" data-tex="\sigma"></div></foreignObject><path d="M 368 191.0 L 368 140 L 459 140" fill="none" stroke="#C29E08" stroke-width="2.6" marker-end="url(#lsG-y)" stroke-linejoin="round"/><circle cx="478" cy="140" r="17" fill="#F0F6FC" stroke="#3576C0" stroke-width="2"/><text x="478" y="146" font-size="19" fill="#3576C0" text-anchor="middle" font-weight="700">×</text></g>
<g data-key="plus"><circle cx="478" cy="58" r="17" fill="#F0F6FC" stroke="#3576C0" stroke-width="2"/><text x="478" y="64" font-size="19" fill="#3576C0" text-anchor="middle" font-weight="700">+</text></g>
<g data-key="tanhc"><path d="M 672 58 L 672 121" fill="none" stroke="#3576C0" stroke-width="2.6" marker-end="url(#lsG-b)" stroke-linejoin="round"/><rect x="636" y="122" width="72" height="36" rx="18" fill="#F0F6FC" stroke="#3576C0" stroke-width="2.2"/><text x="672" y="146" font-size="16" fill="#2A5E9B" text-anchor="middle" font-weight="700">tanh</text><path d="M 672 158 L 672 203" fill="none" stroke="#3576C0" stroke-width="2.6" marker-end="url(#lsG-b)" stroke-linejoin="round"/></g>
<g data-key="ogate"><rect x="550" y="191" width="96" height="62" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="2.2"/><foreignObject x="568" y="196" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:24px;color:#8C7106" data-tex="o"></div></foreignObject><foreignObject x="563" y="228" width="70" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#5E5850" data-tex="\sigma"></div></foreignObject><path d="M 646.0 222 L 653 222" fill="none" stroke="#C29E08" stroke-width="2.6" marker-end="url(#lsG-y)" stroke-linejoin="round"/><circle cx="672" cy="222" r="17" fill="#F0F6FC" stroke="#3576C0" stroke-width="2"/><text x="672" y="228" font-size="19" fill="#3576C0" text-anchor="middle" font-weight="700">×</text></g>
<g data-key="hout"><path d="M 672 239 L 672 332 L 936 332" fill="none" stroke="#73B222" stroke-width="3.4" marker-end="url(#lsG-n)" stroke-linejoin="round"/><path d="M 852 332 L 852 196" fill="none" stroke="#73B222" stroke-width="2.6" marker-end="url(#lsG-n)" stroke-linejoin="round"/><foreignObject x="860" y="339" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:21px;color:#5A8C1C" data-tex="h_t"></div></foreignObject></g>
<g data-key="yout"><rect x="752" y="104" width="184" height="90" rx="12" fill="#FFFFFF" stroke="#73B222" stroke-width="2"/><text x="844" y="136" font-size="15" fill="#111111" text-anchor="middle" font-weight="400">output layer</text><text x="844" y="158" font-size="15" fill="#111111" text-anchor="middle" font-weight="400">and softmax</text><foreignObject x="814" y="167" width="60" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#5A8C1C" data-tex="\hat y_t"></div></foreignObject></g>
<g data-key="rnnpath" data-only="1"><path d="M 526.0 222 L 533 222 L 533 332 L 936 332" fill="none" stroke="#73B222" stroke-width="3.4" marker-end="url(#lsG-n)" stroke-linejoin="round"/><foreignObject x="860" y="339" width="60" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:21px;color:#5A8C1C" data-tex="h_t"></div></foreignObject></g>
<g data-key="redpath" data-only="1"><path d="M 24 300 L 478 300 L 478 255.0" fill="none" stroke="#C30B0A" stroke-width="5" stroke-linejoin="round"/><path d="M 526.0 222 L 533 222 L 533 332 L 936 332" fill="none" stroke="#C30B0A" stroke-width="5" stroke-linejoin="round"/><foreignObject x="548" y="369" width="380" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:15px;color:#A30908;font-weight:700"><span>every time step: times <span data-tex="W_{hh}"></span> and tanh</span></div></foreignObject></g>
<g data-key="cpath" data-only="1"><path d="M 24 58 L 936 58" fill="none" stroke="#3576C0" stroke-width="10" stroke-linejoin="round"/><text x="480" y="102" font-size="15" fill="#2A5E9B" text-anchor="start" font-weight="700">there is no weight matrix on this line</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="cell hin cline" data-focus="hin">
      <div class="step-kicker">Step 1 · inputs</div>
      <h4>At the first time step the memory is empty</h4>
      <div class="math-display" data-tex="\begin{gathered}x_1=\langle\text{BOS}\rangle=(1;\,0;\,0;\,0),\qquad h_0=(0;\,0),\qquad c_0=(0;\,0)\\x_1W_x=\text{row 1 of the matrix }W_x,\qquad h_0W_h=0\end{gathered}"></div><p>The input is the token ⟨BOS⟩, its one-hot vector is <span class="math-inline" data-tex="x_1=(1;0;0;0)"></span>. The memory is still empty: <span class="math-inline" data-tex="h_0 = 0"></span> and <span class="math-inline" data-tex="c_0 = 0"></span>. This gives two simplifications. Multiplying a one-hot row by a matrix picks one row of the matrix, the one where the one stands. And the term <span class="math-inline" data-tex="h_0W_h"></span> is zero. So the pre-activation of each gate equals the first row of its matrix <span class="math-inline" data-tex="W_x"></span> plus the bias.</p>
    </div>
    <div class="step-panel" data-on="cell hin cline forget" data-focus="forget">
      <div class="step-kicker">Step 2 · forget gate</div>
      <h4><span class="math-inline" data-tex="f_1"></span>: how much of the memory to keep</h4>
      <div class="math-display" data-tex="\begin{gathered}f_1=\sigma\left(x_1W_{xf}+h_0W_{hf}+b_f\right)\\a_f=\left(0.2;\ -0.3\right)+\left(1;\ 1\right)=\left(1.2;\ 0.7\right)\\f_1=\sigma(a_f)=\left(0.7685;\ 0.6682\right)\end{gathered}"></div><p>The ⟨BOS⟩ row of <span class="math-inline" data-tex="W_{xf}"></span> is <span class="math-inline" data-tex="(0.2;\,-0.3)"></span>, the bias is <span class="math-inline" data-tex="b_f=(1;\,1)"></span>. The sum is <span class="math-inline" data-tex="(1.2;\,0.7)"></span>, and the sigmoid gives <span class="math-inline" data-tex="(0.7685;\,0.6682)"></span>. The bias of 1 is chosen on purpose: this way the gate lets through about 73 % of the memory from the very start. Part 6 explains why this is done. At the first time step there is nothing to forget, <span class="math-inline" data-tex="f_1\odot c_0 = 0"></span> for any <span class="math-inline" data-tex="f_1"></span>.</p>
    </div>
    <div class="step-panel" data-on="cell hin cline forget input" data-focus="input">
      <div class="step-kicker">Step 3 · input gate</div>
      <h4><span class="math-inline" data-tex="i_1"></span>: how much to write</h4>
      <div class="math-display" data-tex="\begin{gathered}i_1=\sigma\left(x_1W_{xi}+h_0W_{hi}+b_i\right)\\a_i=\left(0.3;\ 0.6\right)+\left(0;\ 0\right)=\left(0.3;\ 0.6\right)\\i_1=\sigma(a_i)=\left(0.5744;\ 0.6457\right)\end{gathered}"></div><p>The same calculation with its own matrix: the row <span class="math-inline" data-tex="(0.3;\,0.6)"></span>, bias 0, and after the sigmoid <span class="math-inline" data-tex="(0.5744;\,0.6457)"></span>. 57 % of the candidate will be written into the first memory coordinate and 65 % into the second.</p>
    </div>
    <div class="step-panel" data-on="cell hin cline forget input cand" data-focus="cand">
      <div class="step-kicker">Step 4 · candidate</div>
      <h4><span class="math-inline" data-tex="g_1"></span> is the old RNN cell</h4>
      <div class="math-display" data-tex="\begin{gathered}g_1=\tanh\left(x_1W_{xg}+h_0W_{hg}+b_g\right)\\a_g=\left(0.5;\ -0.4\right)+\left(0.1;\ -0.1\right)=\left(0.6;\ -0.5\right)\\g_1=\tanh(a_g)=\left(0.5370;\ -0.4621\right)\end{gathered}"></div><p>We took the candidate weights from the RNN article: <span class="math-inline" data-tex="W_{xg}=W_{xh}"></span>, <span class="math-inline" data-tex="W_{hg}=W_{hh}"></span>, <span class="math-inline" data-tex="b_g=b_h"></span>. So <span class="math-inline" data-tex="g_1"></span> matches <span class="math-inline" data-tex="h_1"></span> from that article to the last digit: <span class="math-inline" data-tex="(0.5370;\,-0.4621)"></span>. The LSTM keeps the RNN cell inside and surrounds it with three gates.</p>
    </div>
    <div class="step-panel" data-on="cell hin cline forget input cand plus" data-focus="plus input">
      <div class="step-kicker">Step 5 · memory update</div>
      <h4><span class="math-inline" data-tex="c_1 = f_1\odot c_0 + i_1\odot g_1"></span></h4>
      <div class="math-display" data-tex="\begin{gathered}c_1=f_1\odot c_0+i_1\odot g_1\\=(0;\,0)+\left(0.5744;\ 0.6457\right)\odot\left(0.5370;\ -0.4621\right)\\=\left(0.3085;\ -0.2984\right)\end{gathered}"></div><p>The old memory is zero, so all of <span class="math-inline" data-tex="c_1"></span> is the written part of the candidate: <span class="math-inline" data-tex="0.5744\cdot0.5370 = 0.3085"></span> and <span class="math-inline" data-tex="0.6457\cdot(-0.4621) = -0.2984"></span>. The sign <span class="math-inline" data-tex="\odot"></span> is the elementwise product: first coordinate times first, second times second.</p>
    </div>
    <div class="step-panel" data-on="cell hin cline forget input cand plus tanhc ogate" data-focus="ogate tanhc">
      <div class="step-kicker">Step 6 · output gate</div>
      <h4><span class="math-inline" data-tex="o_1"></span> and <span class="math-inline" data-tex="\tanh c_1"></span></h4>
      <div class="math-display" data-tex="\begin{gathered}o_1=\sigma\left(x_1W_{xo}+h_0W_{ho}+b_o\right)\\a_o=\left(0.4;\ 0.2\right)+\left(0;\ 0\right)=\left(0.4;\ 0.2\right)\\o_1=\sigma(a_o)=\left(0.5987;\ 0.5498\right)\\\tanh c_1=\left(0.2991;\ -0.2898\right)\end{gathered}"></div><p>The output gate is computed like the others: the row <span class="math-inline" data-tex="(0.4;\,0.2)"></span>, the sigmoid, <span class="math-inline" data-tex="\left(0.5987;\ 0.5498\right)"></span>. In parallel the memory is squeezed by <span class="math-inline" data-tex="\tanh"></span>: <span class="math-inline" data-tex="\tanh(0.3085) = 0.2991"></span>, <span class="math-inline" data-tex="\tanh(-0.2984) = -0.2898"></span>.</p>
    </div>
    <div class="step-panel" data-on="cell hin cline forget input cand plus tanhc ogate hout" data-focus="hout">
      <div class="step-kicker">Step 7 · cell output</div>
      <h4><span class="math-inline" data-tex="h_1 = o_1\odot\tanh c_1"></span></h4>
      <div class="math-display" data-tex="\begin{gathered}h_1=o_1\odot\tanh c_1\\=\left(0.5987;\ 0.5498\right)\odot\left(0.2991;\ -0.2898\right)=\left(0.1791;\ -0.1594\right)\end{gathered}"></div><p>Multiply coordinate by coordinate: <span class="math-inline" data-tex="0.5987\cdot0.2991 = 0.1791"></span> and <span class="math-inline" data-tex="0.5498\cdot(-0.2898) = -0.1594"></span>. This is <span class="math-inline" data-tex="h_1"></span>. It is three times smaller than <span class="math-inline" data-tex="h_1"></span> of the RNN: the output gate and the input gate each let through about a half, and these shares are multiplied.</p>
    </div>
    <div class="step-panel" data-on="cell hin cline forget input cand plus tanhc ogate hout yout" data-focus="yout">
      <div class="step-kicker">Step 8 · answer of the time step</div>
      <h4>The output layer is the same as in the RNN</h4>
      <div class="math-display" data-tex="\begin{gathered}z_1=h_1W_{hy}+b_y=\left(0.1653;\ -0.0851;\ -0.0727;\ -0.0279\right)\\\hat y_1=\operatorname{softmax}(z_1)=\left(0.2949;\ 0.2296;\ 0.2324;\ 0.2431\right)\\l_1=-\ln\hat y_1(\text{you})=-\ln 0.2296=1.4715\end{gathered}"></div><p>From here on everything is as in the RNN: <span class="math-inline" data-tex="z_1 = h_1W_{hy}+b_y"></span>, softmax, cross-entropy. The next token should be you, its probability is <span class="math-inline" data-tex="0.2296"></span>, and the error of the time step is <span class="math-inline" data-tex="-\ln 0.2296 = 1.4715"></span>. For the RNN it was 1.9253 at this time step: the difference comes only from the changed <span class="math-inline" data-tex="h_1"></span>.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Switch steps with the buttons or the ← → keys when the scene is in focus.</p>

### Working it out by hand: the first time step

<p>
  We repeat the calculation from the scene on paper. Each coordinate is computed separately, so it is enough to know how to compute the sigmoid and <span class="math-inline" data-tex="\tanh"></span> of one number. On the calculator you need the <span class="math-inline" data-tex="e^x"></span> key.
</p>

<div class="worked-example">
<div class="worked-label">Forget gate f₁</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">formula</div><div class="math-display worked-trace-math" data-tex="f_1=\sigma\left(x_1W_{xf}+h_0W_{hf}+b_f\right)"></div><div class="worked-trace-note">x₁ = ⟨BOS⟩, h₀ = 0</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">pre-activation</div><div class="math-display worked-trace-math" data-tex="a_f=\left(0.2;\ -0.3\right)+(0;\,0)+(1;\,1)=\left(1.2;\ 0.7\right)"></div><div class="worked-trace-note">first row of <span class="math-inline" data-tex="W_{xf}"></span> plus the bias</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">1st coord.</div><div class="math-display worked-trace-math" data-tex="\sigma(1.2000)=\frac{1}{1+e^{-1.2000}}=\frac{1}{1+0.3012}=0.7685"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">2nd coord.</div><div class="math-display worked-trace-math" data-tex="\sigma(0.7000)=\frac{1}{1+e^{-0.7000}}=\frac{1}{1+0.4966}=0.6682"></div><div class="worked-trace-note"></div></div>
</div>
</div>

<div class="worked-example">
<div class="worked-label">Input gate i₁ and output gate o₁</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">formulas</div><div class="math-display worked-trace-math" data-tex="i_1=\sigma\left(x_1W_{xi}+b_i\right),\qquad o_1=\sigma\left(x_1W_{xo}+b_o\right)"></div><div class="worked-trace-note">the term with h₀ is zero</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">i, 1st</div><div class="math-display worked-trace-math" data-tex="\sigma(0.3000)=\frac{1}{1+e^{-0.3000}}=\frac{1}{1+0.7408}=0.5744"></div><div class="worked-trace-note">row of <span class="math-inline" data-tex="W_{xi}"></span>: (0.3; 0.6)</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">i, 2nd</div><div class="math-display worked-trace-math" data-tex="\sigma(0.6000)=\frac{1}{1+e^{-0.6000}}=\frac{1}{1+0.5488}=0.6457"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">o, 1st</div><div class="math-display worked-trace-math" data-tex="\sigma(0.4000)=\frac{1}{1+e^{-0.4000}}=\frac{1}{1+0.6703}=0.5987"></div><div class="worked-trace-note">row of <span class="math-inline" data-tex="W_{xo}"></span>: (0.4; 0.2)</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">o, 2nd</div><div class="math-display worked-trace-math" data-tex="\sigma(0.2000)=\frac{1}{1+e^{-0.2000}}=\frac{1}{1+0.8187}=0.5498"></div><div class="worked-trace-note"></div></div>
</div>
</div>

<div class="worked-example">
<div class="worked-label">Candidate g₁</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">formula</div><div class="math-display worked-trace-math" data-tex="g_1=\tanh\left(x_1W_{xg}+h_0W_{hg}+b_g\right)"></div><div class="worked-trace-note">the same weights as in the RNN</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">pre-activation</div><div class="math-display worked-trace-math" data-tex="a_g=\left(0.5;\ -0.4\right)+\left(0.1;\ -0.1\right)=\left(0.6;\ -0.5\right)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">1st coord.</div><div class="math-display worked-trace-math" data-tex="\tanh(0.6000)=\frac{e^{1.2000}-1}{e^{1.2000}+1}=\frac{2.3201}{4.3201}=0.5370"></div><div class="worked-trace-note"><span class="math-inline" data-tex="\tanh"></span> through the exponential</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">2nd coord.</div><div class="math-display worked-trace-math" data-tex="\tanh(-0.5000)=\frac{e^{-1.0000}-1}{e^{-1.0000}+1}=\frac{-0.6321}{1.3679}=-0.4621"></div><div class="worked-trace-note"></div></div>
</div>
</div>

<div class="worked-example">
<div class="worked-label">Memory c₁ and output h₁</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">formula for c</div><div class="math-display worked-trace-math" data-tex="c_1=f_1\odot c_0+i_1\odot g_1"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">numbers for c</div><div class="math-display worked-trace-math" data-tex="c_1=0+\left(0.5744\cdot0.5370;\ 0.6457\cdot(-0.4621)\right)=\left(0.3085;\ -0.2984\right)"></div><div class="worked-trace-note">c₀ = 0, nothing to forget</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">tanh c</div><div class="math-display worked-trace-math" data-tex="\tanh(c_1)=\left(\tanh 0.3085;\ \tanh(-0.2984)\right)=\left(0.2991;\ -0.2898\right)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">formula for h</div><div class="math-display worked-trace-math" data-tex="h_1=o_1\odot\tanh(c_1)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">numbers for h</div><div class="math-display worked-trace-math" data-tex="h_1=\left(0.5987\cdot0.2991;\ 0.5498\cdot(-0.2898)\right)=\left(0.1791;\ -0.1594\right)"></div><div class="worked-trace-note"></div></div>
</div>
</div>

<div class="worked-example">
<div class="worked-label">Answer of the first time step</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">formula</div><div class="math-display worked-trace-math" data-tex="z_1=h_1W_{hy}+b_y,\qquad \hat y_1=\operatorname{softmax}(z_1),\qquad l_1=-\ln\hat y_1(\text{you})"></div><div class="worked-trace-note">output layer of the RNN</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">z, you</div><div class="math-display worked-trace-math" data-tex="z_1(\text{you})=0.1791\cdot(-0.5)+(-0.1594)\cdot0.6+0.1=-0.0851"></div><div class="worked-trace-note">second column of <span class="math-inline" data-tex="W_{hy}"></span></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">all z</div><div class="math-display worked-trace-math" data-tex="z_1=\left(0.1653;\ -0.0851;\ -0.0727;\ -0.0279\right)"></div><div class="worked-trace-note">the same for the other three columns</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">exponentials</div><div class="math-display worked-trace-math" data-tex="e^{z_1}=\left(1.1797;\ 0.9184;\ 0.9299;\ 0.9725\right),\qquad \textstyle\sum=  4.0004"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">probability</div><div class="math-display worked-trace-math" data-tex="\hat y_1(\text{you})=\frac{0.9184}{4.0004}=0.2296"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">error</div><div class="math-display worked-trace-math" data-tex="l_1=-\ln 0.2296=1.4715"></div><div class="worked-trace-note">for the RNN it was 1.9253 at this time step</div></div>
</div>
<p class="worked-reading">The logits are almost equal, and the probabilities are close to 1/4: a small <span class="math-inline" data-tex="h_1"></span> shifts the output only slightly. Training should make <span class="math-inline" data-tex="h"></span> informative.</p>
</div>

## Part 4. Forward on the whole sentence

<div class="stage" id="stageUnroll" tabindex="0">
  <div class="stage-figure">
<svg id="lsU" viewBox="0 0 960 340" role="img" aria-label="An LSTM unrolled over three time steps"><style>#lsU { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="lsU-g" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#5E5850"/></marker><marker id="lsU-b" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#3576C0"/></marker><marker id="lsU-r" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#C30B0A"/></marker><marker id="lsU-y" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#C29E08"/></marker><marker id="lsU-n" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#73B222"/></marker></defs>
<g data-key="lines"><path d="M 24 108 L 936 108" fill="none" stroke="#3576C0" stroke-width="4" marker-end="url(#lsU-b)" stroke-linejoin="round"/><path d="M 24 238 L 936 238" fill="none" stroke="#73B222" stroke-width="3" marker-end="url(#lsU-n)" stroke-linejoin="round"/></g>
<g data-key="c0"><foreignObject x="37" y="73" width="50" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#2A5E9B" data-tex="c_0"></div></foreignObject><foreignObject x="37" y="245" width="50" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5A8C1C" data-tex="h_0"></div></foreignObject></g>
<g data-key="cell1"><rect x="110" y="82" width="190" height="180" rx="14" fill="#F0FAF0" stroke="#73B222" stroke-width="2"/><text x="122" y="128" font-size="12" fill="#5A8C1C" text-anchor="start" font-weight="700" letter-spacing="0.06em">TIME STEP 1</text><rect x="123" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="125" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="f"></div></foreignObject><foreignObject x="122" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="166" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="168" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="i"></div></foreignObject><foreignObject x="165" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="209" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="211" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="g"></div></foreignObject><foreignObject x="208" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\tanh"></div></foreignObject><rect x="252" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="254" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="o"></div></foreignObject><foreignObject x="251" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><path d="M 155 300 L 155 267" fill="none" stroke="#5E5850" stroke-width="2.2" marker-end="url(#lsU-g)" stroke-linejoin="round"/><foreignObject x="80" y="300" width="150" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111" data-tex="x_1=\text{⟨BOS⟩}"></div></foreignObject></g>
<g data-key="out1"><path d="M 275 238 L 275 62" fill="none" stroke="#73B222" stroke-width="2.4" marker-end="url(#lsU-n)" stroke-linejoin="round"/><rect x="109" y="10" width="192" height="52" rx="10" fill="#FFFFFF" stroke="#73B222" stroke-width="2"/><foreignObject x="112" y="21" width="186" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#5A8C1C" data-tex="\hat y_1(\text{you}),\ \ l_1"></div></foreignObject></g>
<g data-key="v1"><foreignObject x="317" y="73" width="50" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#2A5E9B" data-tex="c_1"></div></foreignObject><foreignObject x="317" y="245" width="50" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5A8C1C" data-tex="h_1"></div></foreignObject></g>
<g data-key="cell2"><rect x="385" y="82" width="190" height="180" rx="14" fill="#F0FAF0" stroke="#73B222" stroke-width="2"/><text x="397" y="128" font-size="12" fill="#5A8C1C" text-anchor="start" font-weight="700" letter-spacing="0.06em">TIME STEP 2</text><rect x="398" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="400" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="f"></div></foreignObject><foreignObject x="397" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="441" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="443" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="i"></div></foreignObject><foreignObject x="440" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="484" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="486" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="g"></div></foreignObject><foreignObject x="483" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\tanh"></div></foreignObject><rect x="527" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="529" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="o"></div></foreignObject><foreignObject x="526" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><path d="M 430 300 L 430 267" fill="none" stroke="#5E5850" stroke-width="2.2" marker-end="url(#lsU-g)" stroke-linejoin="round"/><foreignObject x="355" y="300" width="150" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111" data-tex="x_2=\text{you}"></div></foreignObject></g>
<g data-key="out2"><path d="M 550 238 L 550 62" fill="none" stroke="#73B222" stroke-width="2.4" marker-end="url(#lsU-n)" stroke-linejoin="round"/><rect x="384" y="10" width="192" height="52" rx="10" fill="#FFFFFF" stroke="#73B222" stroke-width="2"/><foreignObject x="387" y="21" width="186" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#5A8C1C" data-tex="\hat y_2(\text{will}),\ \ l_2"></div></foreignObject></g>
<g data-key="v2"><foreignObject x="592" y="73" width="50" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#2A5E9B" data-tex="c_2"></div></foreignObject><foreignObject x="592" y="245" width="50" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5A8C1C" data-tex="h_2"></div></foreignObject></g>
<g data-key="cell3"><rect x="660" y="82" width="190" height="180" rx="14" fill="#F0FAF0" stroke="#73B222" stroke-width="2"/><text x="672" y="128" font-size="12" fill="#5A8C1C" text-anchor="start" font-weight="700" letter-spacing="0.06em">TIME STEP 3</text><rect x="673" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="675" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="f"></div></foreignObject><foreignObject x="672" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="716" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="718" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="i"></div></foreignObject><foreignObject x="715" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="759" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="761" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="g"></div></foreignObject><foreignObject x="758" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\tanh"></div></foreignObject><rect x="802" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="804" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="o"></div></foreignObject><foreignObject x="801" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><path d="M 705 300 L 705 267" fill="none" stroke="#5E5850" stroke-width="2.2" marker-end="url(#lsU-g)" stroke-linejoin="round"/><foreignObject x="630" y="300" width="150" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111" data-tex="x_3=\text{will}"></div></foreignObject></g>
<g data-key="out3"><path d="M 825 238 L 825 62" fill="none" stroke="#73B222" stroke-width="2.4" marker-end="url(#lsU-n)" stroke-linejoin="round"/><rect x="659" y="10" width="192" height="52" rx="10" fill="#FFFFFF" stroke="#73B222" stroke-width="2"/><foreignObject x="662" y="21" width="186" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#5A8C1C" data-tex="\hat y_3(\text{pass}),\ \ l_3"></div></foreignObject></g>
<g data-key="v3"><foreignObject x="875" y="73" width="50" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#2A5E9B" data-tex="c_3"></div></foreignObject><foreignObject x="875" y="245" width="50" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5A8C1C" data-tex="h_3"></div></foreignObject></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="lines c0 cell1 cell2 cell3 out1 out2 out3 v1 v2 v3" data-focus="lines">
      <div class="step-kicker">Step 1 · unrolling</div>
      <h4>Three copies of one cell</h4>
      <div class="math-display" data-tex="c_t=f_t\odot c_{t-1}+i_t\odot g_t,\qquad h_t=o_t\odot\tanh c_t,\qquad t=1,2,3"></div><p>We unroll the LSTM over three time steps, as we did with the RNN. The memory line <span class="math-inline" data-tex="c"></span> runs along the top, the output line <span class="math-inline" data-tex="h"></span> along the bottom. Four layers work inside each time step: the gates <span class="math-inline" data-tex="f"></span>, <span class="math-inline" data-tex="i"></span>, <span class="math-inline" data-tex="o"></span> and the candidate <span class="math-inline" data-tex="g"></span>. Above the time steps, the probability of the correct next token and the error of the time step are computed.</p>
    </div>
    <div class="step-panel" data-on="lines c0 cell1 out1 v1" data-focus="cell1 v1">
      <div class="step-kicker">Step 2 · time step 1</div>
      <h4>We have already computed the first time step</h4>
      <div class="math-display" data-tex="\begin{gathered}c_1=f_1\odot c_0+i_1\odot g_1,\qquad h_1=o_1\odot\tanh c_1\\c_1=\left(0.3085;\ -0.2984\right)\\h_1=\left(0.1791;\ -0.1594\right),\qquad l_1=1.4715\end{gathered}"></div><p>These are the numbers from the previous scene: the memory is empty, so <span class="math-inline" data-tex="c_1 = i_1\odot g_1"></span>. To the right of the time step you see what goes on: <span class="math-inline" data-tex="c_1"></span> along the upper line and <span class="math-inline" data-tex="h_1"></span> along the lower one.</p>
    </div>
    <div class="step-panel" data-on="lines c0 cell1 cell2 out2 v1 v2" data-focus="cell2 v2">
      <div class="step-kicker">Step 3 · time step 2</div>
      <h4>At the second time step forgetting starts to work</h4>
      <div class="math-display" data-tex="\begin{gathered}f_2=\left(0.6650;\ 0.8155\right),\quad i_2=\left(0.6271;\ 0.4340\right)\\g_2=\left(0.3414;\ 0.5944\right),\quad o_2=\left(0.5086;\ 0.4304\right)\\c_2=f_2\odot c_1+i_2\odot g_2\\=\left(0.2052;\ -0.2433\right)+\left(0.2141;\ 0.2580\right)=\left(0.4193;\ 0.0147\right)\\h_2=o_2\odot\tanh c_2=\left(0.2015;\ 0.0063\right),\qquad l_2=1.4410\end{gathered}"></div><p>Now <span class="math-inline" data-tex="c_1 \ne 0"></span>, and the forget gate begins to matter: <span class="math-inline" data-tex="0.665"></span> of the first memory coordinate is kept, and <span class="math-inline" data-tex="0.8155"></span> of the second. The other term, <span class="math-inline" data-tex="i_2\odot g_2"></span>, is the new entry. The gate wrote <span class="math-inline" data-tex="0.2580"></span> into the second coordinate, and the old memory there was <span class="math-inline" data-tex="-0.2984\cdot0.8155 = -0.2433"></span>; they almost cancelled each other, and <span class="math-inline" data-tex="c_2"></span> in this coordinate is only <span class="math-inline" data-tex="0.0147"></span>.</p><p>The gates now also see <span class="math-inline" data-tex="h_1"></span>: the pre-activation has gained the term <span class="math-inline" data-tex="h_1W_h"></span>. We work out how it is computed by hand below.</p>
    </div>
    <div class="step-panel" data-on="lines c0 cell1 cell2 cell3 out3 v2 v3" data-focus="cell3 v3">
      <div class="step-kicker">Step 4 · time step 3</div>
      <h4>The third time step is computed the same way</h4>
      <div class="math-display" data-tex="\begin{gathered}f_3=\left(0.8401;\ 0.7543\right),\quad i_3=\left(0.6085;\ 0.5204\right)\\g_3=\left(-0.3959;\ 0.1614\right),\quad o_3=\left(0.4456;\ 0.6320\right)\\c_3=f_3\odot c_2+i_3\odot g_3\\=\left(0.3522;\ 0.0111\right)+\left(-0.2409;\ 0.0840\right)=\left(0.1113;\ 0.0951\right)\\h_3=o_3\odot\tanh c_3=\left(0.0494;\ 0.0599\right),\qquad l_3=1.3480\end{gathered}"></div><p>The forget gate at the third time step is <span class="math-inline" data-tex="(0.8401;\,0.7543)"></span>: most of the memory is kept. The first coordinate of the candidate is negative, <span class="math-inline" data-tex="-0.3959"></span>, and the entry <span class="math-inline" data-tex="i_3\odot g_3"></span> lowers the memory from <span class="math-inline" data-tex="0.3522"></span> to <span class="math-inline" data-tex="0.1113"></span>.</p>
    </div>
    <div class="step-panel" data-on="lines c0 cell1 cell2 cell3 out1 out2 out3 v1 v2 v3" data-focus="out1 out2 out3">
      <div class="step-kicker">Step 5 · loss</div>
      <h4>The loss is the mean over three time steps</h4>
      <div class="math-display" data-tex="\begin{gathered}\mathcal L=\tfrac13\left(l_1+l_2+l_3\right)\\=\tfrac13\left(1.4715+1.4410+1.3480\right)=1.4202\\\text{RNN: }\mathcal L=1.5192\end{gathered}"></div><p>The loss of the sequence is computed as in the RNN: the mean of the cross-entropies over the time steps. The result is <span class="math-inline" data-tex="1.4202"></span> against <span class="math-inline" data-tex="1.5192"></span> for the RNN. This says nothing about the quality of LSTM: we chose the gate weights ourselves, and the network has not learned anything. Comparing architectures makes sense only after training, as in Part 1.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Switch steps with the buttons or the ← → keys when the scene is in focus.</p>

### Working it out by hand: the second time step

<p>
  At the second time step <span class="math-inline" data-tex="h_1 \ne 0"></span>, and the pre-activation gains the term <span class="math-inline" data-tex="h_1W_h"></span>: a row of two numbers is multiplied by a <span class="math-inline" data-tex="2\times2"></span> matrix. Each coordinate of the result is a sum of two products: the first coordinate of <span class="math-inline" data-tex="h_1"></span> times the element of the first row, plus the second coordinate times the element of the second row in the same column. The input <span class="math-inline" data-tex="x_2"></span> = you picks the second row of <span class="math-inline" data-tex="W_x"></span>.
</p>

<div class="worked-example">
<div class="worked-label">Forget gate: f₂</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">formula</div><div class="math-display worked-trace-math" data-tex="a_f=x_2W_{xf}+h_1W_{hf}+b_f,\qquad f_2=\sigma(a_f)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">x₂W_x</div><div class="math-display worked-trace-math" data-tex="x_2W_{xf}=\left(-0.4;\ 0.5\right)"></div><div class="worked-trace-note">second row of the matrix</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">h₁W_h</div><div class="math-display worked-trace-math" data-tex="h_1W_{hf}=\left(0.1791\cdot0.3+(-0.1594)\cdot-0.2;\ 0.1791\cdot0.1+(-0.1594)\cdot0.2\right)=\left(0.0856;\ -0.0140\right)"></div><div class="worked-trace-note"><span class="math-inline" data-tex="W_{hf}=\begin{bmatrix}0.3&amp;0.1\\-0.2&amp;0.2\end{bmatrix}"></span></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">sum</div><div class="math-display worked-trace-math" data-tex="a_f=\left(-0.4;\ 0.5\right)+\left(0.0856;\ -0.0140\right)+\left(1.0;\ 1.0\right)=\left(0.6856;\ 1.4860\right)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">value</div><div class="math-display worked-trace-math" data-tex="f_2=\sigma\,\left(0.6856;\ 1.4860\right)=\left(0.6650;\ 0.8155\right)"></div><div class="worked-trace-note"></div></div>
</div>
</div>

<div class="worked-example">
<div class="worked-label">Input gate: i₂</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">formula</div><div class="math-display worked-trace-math" data-tex="a_i=x_2W_{xi}+h_1W_{hi}+b_i,\qquad i_2=\sigma(a_i)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">x₂W_x</div><div class="math-display worked-trace-math" data-tex="x_2W_{xi}=\left(0.5;\ -0.2\right)"></div><div class="worked-trace-note">second row of the matrix</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">h₁W_h</div><div class="math-display worked-trace-math" data-tex="h_1W_{hi}=\left(0.1791\cdot0.2+(-0.1594)\cdot0.1;\ 0.1791\cdot-0.1+(-0.1594)\cdot0.3\right)=\left(0.0199;\ -0.0657\right)"></div><div class="worked-trace-note"><span class="math-inline" data-tex="W_{hi}=\begin{bmatrix}0.2&amp;-0.1\\0.1&amp;0.3\end{bmatrix}"></span></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">sum</div><div class="math-display worked-trace-math" data-tex="a_i=\left(0.5;\ -0.2\right)+\left(0.0199;\ -0.0657\right)+\left(0.0;\ 0.0\right)=\left(0.5199;\ -0.2657\right)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">value</div><div class="math-display worked-trace-math" data-tex="i_2=\sigma\,\left(0.5199;\ -0.2657\right)=\left(0.6271;\ 0.4340\right)"></div><div class="worked-trace-note"></div></div>
</div>
</div>

<div class="worked-example">
<div class="worked-label">Candidate: g₂</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">formula</div><div class="math-display worked-trace-math" data-tex="a_g=x_2W_{xg}+h_1W_{hg}+b_g,\qquad g_2=\tanh(a_g)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">x₂W_x</div><div class="math-display worked-trace-math" data-tex="x_2W_{xg}=\left(0.2;\ 0.9\right)"></div><div class="worked-trace-note">second row of the matrix</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">h₁W_h</div><div class="math-display worked-trace-math" data-tex="h_1W_{hg}=\left(0.1791\cdot0.4+(-0.1594)\cdot0.1;\ 0.1791\cdot-0.2+(-0.1594)\cdot0.5\right)=\left(0.0557;\ -0.1155\right)"></div><div class="worked-trace-note"><span class="math-inline" data-tex="W_{hg}=\begin{bmatrix}0.4&amp;-0.2\\0.1&amp;0.5\end{bmatrix}"></span></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">sum</div><div class="math-display worked-trace-math" data-tex="a_g=\left(0.2;\ 0.9\right)+\left(0.0557;\ -0.1155\right)+\left(0.1;\ -0.1\right)=\left(0.3557;\ 0.6845\right)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">value</div><div class="math-display worked-trace-math" data-tex="g_2=\tanh\,\left(0.3557;\ 0.6845\right)=\left(0.3414;\ 0.5944\right)"></div><div class="worked-trace-note"></div></div>
</div>
</div>

<div class="worked-example">
<div class="worked-label">Output gate: o₂</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">formula</div><div class="math-display worked-trace-math" data-tex="a_o=x_2W_{xo}+h_1W_{ho}+b_o,\qquad o_2=\sigma(a_o)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">x₂W_x</div><div class="math-display worked-trace-math" data-tex="x_2W_{xo}=\left(0.1;\ -0.3\right)"></div><div class="worked-trace-note">second row of the matrix</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">h₁W_h</div><div class="math-display worked-trace-math" data-tex="h_1W_{ho}=\left(0.1791\cdot-0.1+(-0.1594)\cdot0.3;\ 0.1791\cdot0.2+(-0.1594)\cdot0.1\right)=\left(-0.0657;\ 0.0199\right)"></div><div class="worked-trace-note"><span class="math-inline" data-tex="W_{ho}=\begin{bmatrix}-0.1&amp;0.2\\0.3&amp;0.1\end{bmatrix}"></span></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">sum</div><div class="math-display worked-trace-math" data-tex="a_o=\left(0.1;\ -0.3\right)+\left(-0.0657;\ 0.0199\right)+\left(0.0;\ 0.0\right)=\left(0.0343;\ -0.2801\right)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">value</div><div class="math-display worked-trace-math" data-tex="o_2=\sigma\,\left(0.0343;\ -0.2801\right)=\left(0.5086;\ 0.4304\right)"></div><div class="worked-trace-note"></div></div>
</div>
</div>

<div class="worked-example">
<div class="worked-label">Memory and output of the second time step</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">formula for c</div><div class="math-display worked-trace-math" data-tex="c_2=f_2\odot c_1+i_2\odot g_2"></div><div class="worked-trace-note">first forget, then write</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">forgotten</div><div class="math-display worked-trace-math" data-tex="f_2\odot c_1=\left(0.6650\cdot0.3085;\ 0.8155\cdot(-0.2984)\right)=\left(0.2052;\ -0.2433\right)"></div><div class="worked-trace-note">old memory, weakened</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">written</div><div class="math-display worked-trace-math" data-tex="i_2\odot g_2=\left(0.6271\cdot0.3414;\ 0.4340\cdot0.5944\right)=\left(0.2141;\ 0.2580\right)"></div><div class="worked-trace-note">new portion</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">c₂</div><div class="math-display worked-trace-math" data-tex="c_2=\left(0.2052;\ -0.2433\right)+\left(0.2141;\ 0.2580\right)=\left(0.4193;\ 0.0147\right)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">h₂</div><div class="math-display worked-trace-math" data-tex="h_2=o_2\odot\tanh(c_2)=\left(0.5086;\ 0.4304\right)\odot\left(0.3963;\ 0.0147\right)=\left(0.2015;\ 0.0063\right)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">error</div><div class="math-display worked-trace-math" data-tex="\hat y_2(\text{will})=0.2367,\qquad l_2=-\ln0.2367=1.4410"></div><div class="worked-trace-note">for the RNN it was 1.3120</div></div>
</div>
<p class="worked-reading">In the second coordinate the old memory and the new entry have opposite signs and almost equal magnitudes, so <span class="math-inline" data-tex="c_2"></span> is almost zero there. This is how the gates “overwrite” a coordinate: they forget the old value and put in a new one.</p>
</div>

<p>The third time step is computed the same way. All values of the forward pass are collected in one table.</p>

<div class="lstm-table"><table class="shape-table">
  <tr><th>quantity</th><th>time step 1 · ⟨BOS⟩</th><th>time step 2 · you</th><th>time step 3 · will</th></tr>
  <tr><td>forget gate <span class="math-inline" data-tex="f_t"></span></td><td>(0.7685; 0.6682)</td><td>(0.6650; 0.8155)</td><td>(0.8401; 0.7543)</td></tr>
  <tr><td>input gate <span class="math-inline" data-tex="i_t"></span></td><td>(0.5744; 0.6457)</td><td>(0.6271; 0.4340)</td><td>(0.6085; 0.5204)</td></tr>
  <tr><td>candidate <span class="math-inline" data-tex="g_t"></span></td><td>(0.5370; −0.4621)</td><td>(0.3414; 0.5944)</td><td>(−0.3959; 0.1614)</td></tr>
  <tr><td>output gate <span class="math-inline" data-tex="o_t"></span></td><td>(0.5987; 0.5498)</td><td>(0.5086; 0.4304)</td><td>(0.4456; 0.6320)</td></tr>
  <tr><td><span class="math-inline" data-tex="f_t\odot c_{t-1}"></span></td><td>(0.0000; 0.0000)</td><td>(0.2052; −0.2433)</td><td>(0.3522; 0.0111)</td></tr>
  <tr><td><span class="math-inline" data-tex="i_t\odot g_t"></span></td><td>(0.3085; −0.2984)</td><td>(0.2141; 0.2580)</td><td>(−0.2409; 0.0840)</td></tr>
  <tr><td>memory <span class="math-inline" data-tex="c_t"></span></td><td>(0.3085; −0.2984)</td><td>(0.4193; 0.0147)</td><td>(0.1113; 0.0951)</td></tr>
  <tr><td><span class="math-inline" data-tex="\tanh c_t"></span></td><td>(0.2991; −0.2898)</td><td>(0.3963; 0.0147)</td><td>(0.1109; 0.0948)</td></tr>
  <tr><td>output <span class="math-inline" data-tex="h_t"></span></td><td>(0.1791; −0.1594)</td><td>(0.2015; 0.0063)</td><td>(0.0494; 0.0599)</td></tr>
  <tr><td><span class="math-inline" data-tex="\hat y_t"></span>(target)</td><td>0.2296 (you)</td><td>0.2367 (will)</td><td>0.2598 (pass)</td></tr>
  <tr><td>error <span class="math-inline" data-tex="l_t"></span></td><td>1.4715</td><td>1.4410</td><td>1.3480</td></tr>
  <tr><td>RNN error</td><td>1.9253</td><td>1.3120</td><td>1.3204</td></tr>
</table></div>

### What forward has to store

<p>
  For the backward pass, each time step needs the input <span class="math-inline" data-tex="x_t"></span>, the previous <span class="math-inline" data-tex="h_{t-1}"></span> and <span class="math-inline" data-tex="c_{t-1}"></span>, the values of the four layers <span class="math-inline" data-tex="f_t, i_t, g_t, o_t"></span>, the memory <span class="math-inline" data-tex="c_t"></span> and <span class="math-inline" data-tex="\tanh c_t"></span>. For the RNN, <span class="math-inline" data-tex="x_t"></span> and <span class="math-inline" data-tex="h_t"></span> were enough. So on a long sequence an LSTM takes about five times more GPU memory than an RNN of the same size: one more reason for the truncated BPTT from the RNN article.
</p>

## Part 5. The backward pass through time

<p>
  In an RNN one stream went back, <span class="math-inline" data-tex="dh_t"></span>. In an LSTM there are two: <span class="math-inline" data-tex="dh_t"></span> along the lower line and <span class="math-inline" data-tex="dc_t"></span> along the upper one. Six lines define the whole recursion. Here <span class="math-inline" data-tex="da_{k,t}"></span> is the gradient with respect to the pre-activation of layer <span class="math-inline" data-tex="k"></span> at time step <span class="math-inline" data-tex="t"></span>, that is, with respect to the sum before the sigmoid or <span class="math-inline" data-tex="\tanh"></span>.
</p>

<div class="math-display" data-tex="\begin{aligned}
dh_t&amp;=dz_tW_{hy}^{\top}+\textstyle\sum_{k}da_{k,t+1}W_{hk}^{\top}&amp;&amp;\text{own + from }t+1\\
dc_t&amp;=dh_t\odot o_t\odot\left(1-\tanh^2c_t\right)+dc_{t+1}\odot f_{t+1}&amp;&amp;\text{via }h_t\text{ + memory}\\
da_{o,t}&amp;=dh_t\odot\tanh c_t\odot o_t(1-o_t)\\
da_{f,t}&amp;=dc_t\odot c_{t-1}\odot f_t(1-f_t)\\
da_{i,t}&amp;=dc_t\odot g_t\odot i_t(1-i_t)\\
da_{g,t}&amp;=dc_t\odot i_t\odot\left(1-g_t^2\right)
\end{aligned}"></div>

<p>
  Each line comes from one of the six forward pass formulas by the chain rule, read from right to left. The second line is the main one: <span class="math-inline" data-tex="dc_t"></span> has two terms, and the second of them, <span class="math-inline" data-tex="dc_{t+1}\odot f_{t+1}"></span>, follows the path with no matrix and no derivative of <span class="math-inline" data-tex="\tanh"></span>.
</p>

<div class="callout-blue">
<p><strong>Reference: the derivatives we will need</strong></p>
<p>
  A derivative says how many times the output changes when the input is shifted slightly. For the three functions of the cell it is expressed through a value we already have, so nothing has to be recomputed in the backward pass:
</p>
<ul>
  <li>sigmoid: <span class="math-inline" data-tex="\sigma' = \sigma(1-\sigma)"></span>; for <span class="math-inline" data-tex="f = 0.8401"></span> it is <span class="math-inline" data-tex="0.8401\cdot0.1599 = 0.1343"></span>;</li>
  <li><span class="math-inline" data-tex="\tanh"></span>: <span class="math-inline" data-tex="\tanh' = 1-\tanh^2"></span>; for <span class="math-inline" data-tex="\tanh c = 0.1109"></span> it is <span class="math-inline" data-tex="1 - 0.0123 = 0.9877"></span>;</li>
  <li>product <span class="math-inline" data-tex="u\odot v"></span>: the derivative with respect to <span class="math-inline" data-tex="u"></span> is <span class="math-inline" data-tex="v"></span>, and with respect to <span class="math-inline" data-tex="v"></span> it is <span class="math-inline" data-tex="u"></span>. So <span class="math-inline" data-tex="c_t = f_t\odot c_{t-1} + \ldots"></span> gives a gradient with respect to <span class="math-inline" data-tex="f_t"></span> equal to <span class="math-inline" data-tex="dc_t \odot c_{t-1}"></span>.</li>
</ul>
<p>
  The notation <span class="math-inline" data-tex="dX"></span> means the gradient of the loss with respect to <span class="math-inline" data-tex="X"></span>, of the same shape as <span class="math-inline" data-tex="X"></span>.
</p>
</div>

<div class="stage" id="stageBack" tabindex="0">
  <div class="stage-figure">
<svg id="lsB" viewBox="0 0 960 340" role="img" aria-label="The backward pass through the unrolled LSTM"><style>#lsB { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="lsB-g" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#5E5850"/></marker><marker id="lsB-b" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#3576C0"/></marker><marker id="lsB-r" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#C30B0A"/></marker><marker id="lsB-y" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#C29E08"/></marker><marker id="lsB-n" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#73B222"/></marker></defs>
<g data-key="lines"><path d="M 24 108 L 936 108" fill="none" stroke="#3576C0" stroke-width="4" marker-end="url(#lsB-b)" stroke-linejoin="round"/><path d="M 24 238 L 936 238" fill="none" stroke="#73B222" stroke-width="3" marker-end="url(#lsB-n)" stroke-linejoin="round"/></g>
<g data-key="c0"><foreignObject x="37" y="73" width="50" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#2A5E9B" data-tex="c_0"></div></foreignObject><foreignObject x="37" y="245" width="50" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:18px;color:#5A8C1C" data-tex="h_0"></div></foreignObject></g>
<g data-key="cell1"><rect x="110" y="82" width="190" height="180" rx="14" fill="#F0FAF0" stroke="#73B222" stroke-width="2"/><text x="122" y="128" font-size="12" fill="#5A8C1C" text-anchor="start" font-weight="700" letter-spacing="0.06em">TIME STEP 1</text><rect x="123" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="125" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="f"></div></foreignObject><foreignObject x="122" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="166" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="168" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="i"></div></foreignObject><foreignObject x="165" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="209" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="211" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="g"></div></foreignObject><foreignObject x="208" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\tanh"></div></foreignObject><rect x="252" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="254" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="o"></div></foreignObject><foreignObject x="251" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><path d="M 155 300 L 155 267" fill="none" stroke="#5E5850" stroke-width="2.2" marker-end="url(#lsB-g)" stroke-linejoin="round"/><foreignObject x="80" y="300" width="150" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111" data-tex="x_1=\text{⟨BOS⟩}"></div></foreignObject></g>
<g data-key="out1"><path d="M 275 62 L 275 232" fill="none" stroke="#C30B0A" stroke-width="2.6" marker-end="url(#lsB-r)" stroke-linejoin="round"/><rect x="109" y="10" width="192" height="52" rx="10" fill="#FFFFFF" stroke="#C30B0A" stroke-width="2"/><foreignObject x="112" y="21" width="186" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#A30908;font-weight:400"><span>time step error → <span data-tex="dz_1"></span></span></div></foreignObject></g>
<g data-key="v1"><path d="M 366 124 L 318 124" fill="none" stroke="#C30B0A" stroke-width="2.6" marker-end="url(#lsB-r)" stroke-linejoin="round"/><foreignObject x="297" y="131" width="90" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908" data-tex="dc_1"></div></foreignObject><path d="M 366 222 L 318 222" fill="none" stroke="#C30B0A" stroke-width="2.6" marker-end="url(#lsB-r)" stroke-linejoin="round"/><foreignObject x="294" y="186" width="96" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908" data-tex="dh_1"></div></foreignObject></g>
<g data-key="cell2"><rect x="385" y="82" width="190" height="180" rx="14" fill="#F0FAF0" stroke="#73B222" stroke-width="2"/><text x="397" y="128" font-size="12" fill="#5A8C1C" text-anchor="start" font-weight="700" letter-spacing="0.06em">TIME STEP 2</text><rect x="398" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="400" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="f"></div></foreignObject><foreignObject x="397" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="441" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="443" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="i"></div></foreignObject><foreignObject x="440" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="484" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="486" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="g"></div></foreignObject><foreignObject x="483" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\tanh"></div></foreignObject><rect x="527" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="529" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="o"></div></foreignObject><foreignObject x="526" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><path d="M 430 300 L 430 267" fill="none" stroke="#5E5850" stroke-width="2.2" marker-end="url(#lsB-g)" stroke-linejoin="round"/><foreignObject x="355" y="300" width="150" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111" data-tex="x_2=\text{you}"></div></foreignObject></g>
<g data-key="out2"><path d="M 550 62 L 550 232" fill="none" stroke="#C30B0A" stroke-width="2.6" marker-end="url(#lsB-r)" stroke-linejoin="round"/><rect x="384" y="10" width="192" height="52" rx="10" fill="#FFFFFF" stroke="#C30B0A" stroke-width="2"/><foreignObject x="387" y="21" width="186" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#A30908;font-weight:400"><span>time step error → <span data-tex="dz_2"></span></span></div></foreignObject></g>
<g data-key="v2"><path d="M 641 124 L 593 124" fill="none" stroke="#C30B0A" stroke-width="2.6" marker-end="url(#lsB-r)" stroke-linejoin="round"/><foreignObject x="572" y="131" width="90" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908" data-tex="dc_2"></div></foreignObject><path d="M 641 222 L 593 222" fill="none" stroke="#C30B0A" stroke-width="2.6" marker-end="url(#lsB-r)" stroke-linejoin="round"/><foreignObject x="569" y="186" width="96" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#A30908" data-tex="dh_2"></div></foreignObject></g>
<g data-key="cell3"><rect x="660" y="82" width="190" height="180" rx="14" fill="#F0FAF0" stroke="#73B222" stroke-width="2"/><text x="672" y="128" font-size="12" fill="#5A8C1C" text-anchor="start" font-weight="700" letter-spacing="0.06em">TIME STEP 3</text><rect x="673" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="675" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="f"></div></foreignObject><foreignObject x="672" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="716" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="718" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="i"></div></foreignObject><foreignObject x="715" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="759" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="761" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="g"></div></foreignObject><foreignObject x="758" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\tanh"></div></foreignObject><rect x="802" y="160" width="34" height="40" rx="7" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.8"/><foreignObject x="804" y="162" width="30" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#8C7106" data-tex="o"></div></foreignObject><foreignObject x="801" y="182" width="36" height="18"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:11px;color:#5E5850" data-tex="\sigma"></div></foreignObject><path d="M 705 300 L 705 267" fill="none" stroke="#5E5850" stroke-width="2.2" marker-end="url(#lsB-g)" stroke-linejoin="round"/><foreignObject x="630" y="300" width="150" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111" data-tex="x_3=\text{will}"></div></foreignObject></g>
<g data-key="out3"><path d="M 825 62 L 825 232" fill="none" stroke="#C30B0A" stroke-width="2.6" marker-end="url(#lsB-r)" stroke-linejoin="round"/><rect x="659" y="10" width="192" height="52" rx="10" fill="#FFFFFF" stroke="#C30B0A" stroke-width="2"/><foreignObject x="662" y="21" width="186" height="30"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#A30908;font-weight:400"><span>time step error → <span data-tex="dz_3"></span></span></div></foreignObject></g>
<g data-key="v3"><text x="900" y="138" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">no step 4</text><text x="900" y="216" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">no step 4</text></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="lines out1 out2 out3" data-focus="out1 out2 out3">
      <div class="step-kicker">Step 1 · errors of the time steps</div>
      <h4>The start is the same as in the RNN</h4>
      <div class="math-display" data-tex="\begin{gathered}dz_t=\frac{\hat y_t-y_t}{3},\qquad dh_t^{\text{out}}=dz_tW_{hy}^{\top}\\dh_3^{\text{out}}=\left(-0.0143;\ -0.0924\right),\quad dh_2^{\text{out}}=\left(-0.2015;\ -0.0026\right)\\dh_1^{\text{out}}=\left(0.2361;\ -0.1827\right)\end{gathered}"></div><p>Each time step produces its own error, and the gradient of this error with respect to the logits is <span class="math-inline" data-tex="dz_t = (\hat y_t - y_t)/3"></span>: the probabilities minus the one-hot target, divided by the number of time steps. The output layer turns it into the gradient with respect to <span class="math-inline" data-tex="h_t"></span>: <span class="math-inline" data-tex="dh_t^{\text{out}} = dz_tW_{hy}^{\top}"></span>. All these calculations are local; the time steps are not connected yet.</p>
    </div>
    <div class="step-panel" data-on="lines cell3 out3 v3" data-focus="cell3">
      <div class="step-kicker">Step 2 · time step 3: <span class="math-inline" data-tex="dh"></span> and <span class="math-inline" data-tex="dc"></span></div>
      <h4>The gradient arrives at <span class="math-inline" data-tex="h"></span> and passes to <span class="math-inline" data-tex="c"></span></h4>
      <div class="math-display" data-tex="\begin{gathered}dh_3=dh_3^{\text{out}}+0\\=\left(-0.0143;\ -0.0924\right)\\dc_3=dh_3\odot o_3\odot\left(1-\tanh^2c_3\right)+0\\=\left(-0.0063;\ -0.0579\right)\end{gathered}"></div><p>At the last time step nothing arrives from above: there is no next time step. So <span class="math-inline" data-tex="dh_3 = dh_3^{\text{out}}"></span>. Then comes the chain rule for the formula <span class="math-inline" data-tex="h_3 = o_3\odot\tanh c_3"></span>: the gradient reaches the memory multiplied by <span class="math-inline" data-tex="o_3"></span> and by the derivative of <span class="math-inline" data-tex="\tanh"></span>, that is, by <span class="math-inline" data-tex="1-\tanh^2c_3"></span>.</p>
    </div>
    <div class="step-panel" data-on="lines cell3 out3 v3" data-focus="cell3">
      <div class="step-kicker">Step 3 · time step 3: gates</div>
      <h4>Gradients of the four pre-activations</h4>
      <div class="math-display" data-tex="\begin{gathered}da_f=dc_3\odot c_2\odot f_3(1-f_3)=\left(-0.0004;\ -0.0002\right)\\da_i=dc_3\odot g_3\odot i_3(1-i_3)=\left(0.0006;\ -0.0023\right)\\da_g=dc_3\odot i_3\odot(1-g_3^2)=\left(-0.0032;\ -0.0293\right)\\da_o=dh_3\odot\tanh c_3\odot o_3(1-o_3)=\left(-0.0004;\ -0.0020\right)\end{gathered}"></div><p>Each gate gets its share. From <span class="math-inline" data-tex="c_3 = f_3\odot c_2 + i_3\odot g_3"></span>: the gradient with respect to <span class="math-inline" data-tex="f_3"></span> is <span class="math-inline" data-tex="dc_3\odot c_2"></span>, with respect to <span class="math-inline" data-tex="i_3"></span> it is <span class="math-inline" data-tex="dc_3\odot g_3"></span>, with respect to <span class="math-inline" data-tex="g_3"></span> it is <span class="math-inline" data-tex="dc_3\odot i_3"></span>. From <span class="math-inline" data-tex="h_3=o_3\odot\tanh c_3"></span>: with respect to <span class="math-inline" data-tex="o_3"></span> it is <span class="math-inline" data-tex="dh_3\odot\tanh c_3"></span>. Then each is multiplied by the derivative of its own activation: <span class="math-inline" data-tex="\sigma(1-\sigma)"></span> for the gates and <span class="math-inline" data-tex="1-g^2"></span> for the candidate. The results are <span class="math-inline" data-tex="da_f, da_i, da_g, da_o"></span>, the gradients with respect to the pre-activations.</p>
    </div>
    <div class="step-panel" data-on="lines cell2 cell3 v2" data-focus="v2">
      <div class="step-kicker">Step 4 · passing back</div>
      <h4>Two gradients go to time step 2</h4>
      <div class="math-display" data-tex="\begin{gathered}dc_3\odot f_3=\left(-0.0063;\ -0.0579\right)\odot\left(0.8401;\ 0.7543\right)\\=\left(-0.0053;\ -0.0437\right)\\\textstyle\sum_k da_kW_{hk}^{\top}=\left(0.0044;\ -0.0159\right)\qquad(k=i,f,g,o)\end{gathered}"></div><p>Along the upper line <span class="math-inline" data-tex="dc_3\odot f_3"></span> goes to time step 2: the memory gradient multiplied by the forget gate. Along the lower line goes the sum of four terms <span class="math-inline" data-tex="da_kW_{hk}^{\top}"></span>: <span class="math-inline" data-tex="h_2"></span> entered the pre-activations of all four layers of time step 3, and each returns its contribution. The lower path works as in the RNN, but with four matrices instead of one.</p>
    </div>
    <div class="step-panel" data-on="lines cell2 out2 v2" data-focus="cell2">
      <div class="step-kicker">Step 5 · time step 2</div>
      <h4>Its own plus what came from above</h4>
      <div class="math-display" data-tex="\begin{gathered}dh_2=dh_2^{\text{out}}+\textstyle\sum_k da_{k,3}W_{hk}^{\top}=\left(-0.1971;\ -0.0185\right)\\dc_2=dh_2\odot o_2\odot\left(1-\tanh^2c_2\right)+dc_3\odot f_3\\=\left(-0.0845;\ -0.0080\right)+\left(-0.0053;\ -0.0437\right)=\left(-0.0898;\ -0.0516\right)\end{gathered}"></div><p>At time step 2 the gradient with respect to <span class="math-inline" data-tex="h_2"></span> is the sum of its own error <span class="math-inline" data-tex="dh_2^{\text{out}}"></span> and what came from time step 3. The gradient with respect to <span class="math-inline" data-tex="c_2"></span> also has two parts: one from <span class="math-inline" data-tex="h_2"></span> (through <span class="math-inline" data-tex="o_2"></span> and <span class="math-inline" data-tex="\tanh"></span>) and one from <span class="math-inline" data-tex="c_3"></span> along the upper line. After that the gates of time step 2 are computed with the same formulas.</p>
    </div>
    <div class="step-panel" data-on="lines cell1 cell2 out1 v1" data-focus="cell1">
      <div class="step-kicker">Step 6 · time step 1</div>
      <h4>The first time step completes the pass</h4>
      <div class="math-display" data-tex="\begin{gathered}dh_1=dh_1^{\text{out}}+\textstyle\sum_k da_{k,2}W_{hk}^{\top}=\left(0.2187;\ -0.2021\right)\\dc_1=dh_1\odot o_1\odot\left(1-\tanh^2c_1\right)+dc_2\odot f_2\\=\left(0.1192;\ -0.1018\right)+\left(-0.0597;\ -0.0421\right)=\left(0.0595;\ -0.1439\right)\end{gathered}"></div><p>The same calculation once more. At time step 1 <span class="math-inline" data-tex="c_0 = 0"></span>, so <span class="math-inline" data-tex="da_f = dc_1\odot c_0\odot\ldots = 0"></span>: the forget gate of the first time step gets no gradient, because it had nothing to forget. You can see it in the table after the scene: at time step 1 the row <span class="math-inline" data-tex="da_f"></span> is zero.</p>
    </div>
    <div class="step-panel" data-on="lines cell1 cell2 cell3 out1 out2 out3 v1 v2 v3" data-focus="cell1 cell2 cell3">
      <div class="step-kicker">Step 7 · weight gradients</div>
      <h4>The weights are shared, so the contributions of the time steps add up</h4>
      <div class="math-display" data-tex="\begin{gathered}dW_{xk}=\sum_t x_t^{\top}da_{k,t},\qquad dW_{hk}=\sum_t h_{t-1}^{\top}da_{k,t},\qquad db_k=\sum_t da_{k,t}\\db_f=\left(-0.0065;\ 0.0022\right),\quad db_i=\left(0.0012;\ 0.0053\right)\\db_g=\left(-0.0286;\ -0.1169\right),\quad db_o=\left(-0.0042;\ 0.0124\right)\end{gathered}"></div><p>All time steps use the same matrices, so the gradient of each matrix is the sum of the contributions of the time steps. The formula is the same as in the RNN, only repeated for four layers: the transposed input of the time step times the gradient of the pre-activation. For the biases it is enough to add up <span class="math-inline" data-tex="da"></span> over the time steps: these are the row sums of the table after the scene.</p>
    </div>
    <div class="step-panel" data-on="lines cell1 cell2 cell3 out1 out2 out3 v1 v2 v3" data-focus="lines v1 v2">
      <div class="step-kicker">Step 8 · two paths back</div>
      <h4>On the upper line only the product of <span class="math-inline" data-tex="f"></span> remains</h4>
      <div class="math-display" data-tex="\begin{gathered}dc_3\odot f_3\odot f_2\\=\left(-0.0063;\ -0.0579\right)\odot\left(0.8401;\ 0.7543\right)\odot\left(0.6650;\ 0.8155\right)\\=\left(-0.0035;\ -0.0356\right)\end{gathered}"></div><p>Follow the error of the third time step to the memory of the first one along the upper line: <span class="math-inline" data-tex="dc_3"></span> is multiplied by <span class="math-inline" data-tex="f_3"></span>, then by <span class="math-inline" data-tex="f_2"></span>. There are no matrices and no derivatives of <span class="math-inline" data-tex="\tanh"></span> on this path, only the forget gate values, which the network chooses itself. In our example they are 0.67–0.84, and over two time steps the signal is roughly halved. If the gates hold 0.99, after a hundred time steps <span class="math-inline" data-tex="0.99^{100}\approx0.37"></span> remains.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Switch steps with the buttons or the ← → keys when the scene is in focus.</p>

### Working it out by hand: the backward pass at the third time step

<p>
  We start from the end. The formulas follow by the chain rule from two lines of the forward pass, <span class="math-inline" data-tex="c_t = f_t\odot c_{t-1} + i_t\odot g_t"></span> and <span class="math-inline" data-tex="h_t = o_t\odot \tanh c_t"></span>; the reference on derivatives is above.
</p>

<div class="worked-example">
<div class="worked-label">Gradient with respect to the logits and h₃</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">formula</div><div class="math-display worked-trace-math" data-tex="dz_3=\frac{\hat y_3-y_3}{3},\qquad dh_3=dz_3W_{hy}^{\top}+dh_3^{\text{next}}"></div><div class="worked-trace-note">nothing arrives after the last time step: <span class="math-inline" data-tex="dh_3^{\text{next}} = 0"></span></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">dz₃</div><div class="math-display worked-trace-math" data-tex="dz_3=\frac{\left(0.2444;\ 0.2807;\ 0.2152;\ 0.2598\right)-(0;\,0;\,0;\,1)}{3}=\left(0.0815;\ 0.0936;\ 0.0717;\ -0.2467\right)"></div><div class="worked-trace-note">target pass, the fourth coordinate</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">dh₃, 1st</div><div class="math-display worked-trace-math" data-tex="0.0815\cdot0.3+0.0936\cdot(-0.5)+0.0717\cdot0.8+(-0.2467)\cdot0.2=-0.0143"></div><div class="worked-trace-note">first row of <span class="math-inline" data-tex="W_{hy}"></span></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">dh₃, 2nd</div><div class="math-display worked-trace-math" data-tex="0.0815\cdot(-0.7)+0.0936\cdot0.6+0.0717\cdot0.1+(-0.2467)\cdot0.4=-0.0924"></div><div class="worked-trace-note">second row</div></div>
</div>
</div>

<div class="worked-example">
<div class="worked-label">From h₃ into the memory and the output gate</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">formulas</div><div class="math-display worked-trace-math" data-tex="dc_3=dh_3\odot o_3\odot\left(1-\tanh^2c_3\right)+dc_4\odot f_4,\qquad do_3=dh_3\odot\tanh c_3"></div><div class="worked-trace-note"><span class="math-inline" data-tex="dc_4 = 0"></span>: there is no time step 4</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">dc₃, 1st</div><div class="math-display worked-trace-math" data-tex="-0.0143\cdot0.4456\cdot(1-0.1109^2)=-0.0063"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">dc₃, 2nd</div><div class="math-display worked-trace-math" data-tex="-0.0924\cdot0.6320\cdot(1-0.0948^2)=-0.0579"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">do₃</div><div class="math-display worked-trace-math" data-tex="do_3=\left(-0.0143;\ -0.0924\right)\odot\left(0.1109;\ 0.0948\right)=\left(-0.0016;\ -0.0088\right)"></div><div class="worked-trace-note"></div></div>
</div>
</div>

<div class="worked-example">
<div class="worked-label">Pre-activation gradients at time step 3</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">formulas f, i</div><div class="math-display worked-trace-math" data-tex="da_f=dc\odot c_{t-1}\odot f(1-f),\qquad da_i=dc\odot g\odot i(1-i)"></div><div class="worked-trace-note">gradient with respect to the value × derivative of the activation</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">formulas g, o</div><div class="math-display worked-trace-math" data-tex="da_g=dc\odot i\odot(1-g^2),\qquad da_o=do\odot o(1-o)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">da_f, 1st</div><div class="math-display worked-trace-math" data-tex="-0.0063\cdot0.4193\cdot0.8401\cdot0.1599=-0.0004"></div><div class="worked-trace-note">c₂: the memory that the gate weakened</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">da_i, 1st</div><div class="math-display worked-trace-math" data-tex="-0.0063\cdot(-0.3959)\cdot0.6085\cdot0.3915=0.0006"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">da_g, 1st</div><div class="math-display worked-trace-math" data-tex="-0.0063\cdot0.6085\cdot(1-(-0.3959)^2)=-0.0032"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">da_o, 1st</div><div class="math-display worked-trace-math" data-tex="-0.0016\cdot0.4456\cdot0.5544=-0.0004"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">all: f, i</div><div class="math-display worked-trace-math" data-tex="da_f=\left(-0.0004;\ -0.0002\right),\qquad da_i=\left(0.0006;\ -0.0023\right)"></div><div class="worked-trace-note">the second coordinates are computed the same way</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">all: g, o</div><div class="math-display worked-trace-math" data-tex="da_g=\left(-0.0032;\ -0.0293\right),\qquad da_o=\left(-0.0004;\ -0.0020\right)"></div><div class="worked-trace-note"></div></div>
</div>
</div>

<div class="worked-example">
<div class="worked-label">What goes to time step 2</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">along the memory</div><div class="math-display worked-trace-math" data-tex="dc_3\odot f_3=\left(-0.0063;\ -0.0579\right)\odot\left(0.8401;\ 0.7543\right)=\left(-0.0053;\ -0.0437\right)"></div><div class="worked-trace-note">only multiplication by the gate</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">along the output</div><div class="math-display worked-trace-math" data-tex="dh_2^{\text{next}}=da_iW_{hi}^{\top}+da_fW_{hf}^{\top}+da_gW_{hg}^{\top}+da_oW_{ho}^{\top}"></div><div class="worked-trace-note">h₂ entered all four layers of time step 3</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">i and f</div><div class="math-display worked-trace-math" data-tex="\left(0.0004;\ -0.0006\right)\;+\;\left(-0.0001;\ 0.0000\right)"></div><div class="worked-trace-note">contributions of the input and forget gates</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">g and o</div><div class="math-display worked-trace-math" data-tex="+\;\left(0.0046;\ -0.0150\right)\;+\;\left(-0.0004;\ -0.0003\right)"></div><div class="worked-trace-note">contributions of the candidate and the output gate</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">sum</div><div class="math-display worked-trace-math" data-tex="dh_2^{\text{next}}=\left(0.0044;\ -0.0159\right)"></div><div class="worked-trace-note"></div></div>
</div>
</div>

### Working it out by hand: time step 2 collects two streams

<p>
  At the second time step its own error is joined by what came from the third. After that the formulas are the same.
</p>

<div class="worked-example">
<div class="worked-label">dh₂ and dc₂</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">dh₂</div><div class="math-display worked-trace-math" data-tex="dh_2=dz_2W_{hy}^{\top}+dh_2^{\text{next}}=\left(-0.2015;\ -0.0026\right)+\left(0.0044;\ -0.0159\right)=\left(-0.1971;\ -0.0185\right)"></div><div class="worked-trace-note">own + from time step 3</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">through h</div><div class="math-display worked-trace-math" data-tex="dh_2\odot o_2\odot(1-\tanh^2c_2)=\left(-0.0845;\ -0.0080\right)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">along the line</div><div class="math-display worked-trace-math" data-tex="dc_3\odot f_3=\left(-0.0053;\ -0.0437\right)"></div><div class="worked-trace-note">computed above</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">dc₂</div><div class="math-display worked-trace-math" data-tex="dc_2=\left(-0.0845;\ -0.0080\right)+\left(-0.0053;\ -0.0437\right)=\left(-0.0898;\ -0.0516\right)"></div><div class="worked-trace-note"></div></div>
</div>
</div>

<div class="lstm-table"><table class="shape-table">
  <tr><th>quantity</th><th>time step 1</th><th>time step 2</th><th>time step 3</th></tr>
  <tr><td><span class="math-inline" data-tex="dh_t"></span></td><td>(0.2187; −0.2021)</td><td>(−0.1971; −0.0185)</td><td>(−0.0143; −0.0924)</td></tr>
  <tr><td><span class="math-inline" data-tex="dc_t"></span> through <span class="math-inline" data-tex="h_t"></span></td><td>(0.1192; −0.1018)</td><td>(−0.0845; −0.0080)</td><td>(−0.0063; −0.0579)</td></tr>
  <tr><td><span class="math-inline" data-tex="dc_t"></span> from <span class="math-inline" data-tex="c_{t+1}"></span></td><td>(−0.0597; −0.0421)</td><td>(−0.0053; −0.0437)</td><td>(0.0000; 0.0000)</td></tr>
  <tr><td><span class="math-inline" data-tex="dc_t"></span></td><td>(0.0595; −0.1439)</td><td>(−0.0898; −0.0516)</td><td>(−0.0063; −0.0579)</td></tr>
  <tr><td><span class="math-inline" data-tex="da_f"></span></td><td>(0.0000; 0.0000)</td><td>(−0.0062; 0.0023)</td><td>(−0.0004; −0.0002)</td></tr>
  <tr><td><span class="math-inline" data-tex="da_i"></span></td><td>(0.0078; 0.0152)</td><td>(−0.0072; −0.0075)</td><td>(0.0006; −0.0023)</td></tr>
  <tr><td><span class="math-inline" data-tex="da_g"></span></td><td>(0.0243; −0.0731)</td><td>(−0.0497; −0.0145)</td><td>(−0.0032; −0.0293)</td></tr>
  <tr><td><span class="math-inline" data-tex="da_o"></span></td><td>(0.0157; 0.0145)</td><td>(−0.0195; −0.0001)</td><td>(−0.0004; −0.0020)</td></tr>
</table></div>

<div class="worked-example">
<div class="worked-label">Weight gradients: the sum over time steps</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">formulas</div><div class="math-display worked-trace-math" data-tex="dW_{xk}=\sum_{t}x_t^{\top}da_{k,t},\qquad dW_{hk}=\sum_t h_{t-1}^{\top}da_{k,t},\qquad db_k=\sum_t da_{k,t}"></div><div class="worked-trace-note">k = i, f, g, o</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">db_f</div><div class="math-display worked-trace-math" data-tex="db_f=\left(0.0000;\ 0.0000\right)+\left(-0.0062;\ 0.0023\right)+\left(-0.0004;\ -0.0002\right)=\left(-0.0065;\ 0.0022\right)"></div><div class="worked-trace-note">sum of the row <span class="math-inline" data-tex="da_f"></span> over the time steps</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">dW_xf</div><div class="math-display worked-trace-math" data-tex="dW_{xf}=\begin{bmatrix}0.0000&amp;0.0000\\-0.0062&amp;0.0023\\-0.0004&amp;-0.0002\\0.0000&amp;0.0000\end{bmatrix}"></div><div class="worked-trace-note">a token’s row equals <span class="math-inline" data-tex="da_f"></span> of the time step where the token was the input</div></div>
</div>
<p class="worked-reading">The ⟨BOS⟩ row of <span class="math-inline" data-tex="dW_{xf}"></span> is zero although ⟨BOS⟩ was an input: at the first time step <span class="math-inline" data-tex="c_0 = 0"></span>, and the forget gate had no effect. The pass row is zero because pass was never an input.</p>
</div>

### Gradient check and a training step

<p>
  It is easy to make a mistake in such a derivation and hard to notice it, so it is checked numerically. Each of the 68 parameters is shifted by <span class="math-inline" data-tex="\pm\varepsilon"></span>, the loss is recomputed, and the difference is divided by <span class="math-inline" data-tex="2\varepsilon"></span>. With <span class="math-inline" data-tex="\varepsilon = 10^{-6}"></span> the largest discrepancy with the analytic gradient is <span class="math-inline" data-tex="1.7\cdot10^{-10}"></span>: the formulas are correct.
</p>

<div class="worked-example">
<div class="worked-label">One gradient descent step</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">formula</div><div class="math-display worked-trace-math" data-tex="\theta\leftarrow\theta-\eta\,d\theta,\qquad \eta=0.5"></div><div class="worked-trace-note">for each of the 68 values</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">example</div><div class="math-display worked-trace-math" data-tex="b_f\leftarrow(1;\,1)-0.5\cdot\left(-0.0065;\ 0.0022\right)=\left(1.0033;\ 0.9989\right)"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">loss</div><div class="math-display worked-trace-math" data-tex="\mathcal L:\ 1.4202\ \to\ 1.3606"></div><div class="worked-trace-note">for the RNN the same step gave 1.5192 → 1.3478</div></div>
</div>
</div>

## Part 6. Why the gradient reaches the beginning

<p>
  Look again at how the memory passes from one time step to the next. If the gates did not depend on the past, we would have <span class="math-inline" data-tex="\partial c_t/\partial c_{t-1} = \operatorname{diag}(f_t)"></span>, a diagonal matrix with the gate values. In fact <span class="math-inline" data-tex="c_{t-1}"></span> also affects <span class="math-inline" data-tex="c_t"></span> in a roundabout way: through <span class="math-inline" data-tex="h_{t-1} = o_{t-1}\odot\tanh c_{t-1}"></span>, on which all four layers depend. These roundabout terms work as in the RNN: they contain <span class="math-inline" data-tex="W_{h\cdot}"></span> and the derivatives of the activations, and they vanish just as fast. The direct path remains, and over <span class="math-inline" data-tex="k"></span> time steps the gradient on it is multiplied by the product of <span class="math-inline" data-tex="k"></span> vectors <span class="math-inline" data-tex="f"></span>.
</p>

<div class="math-display" data-tex="\frac{\partial c_T}{\partial c_k}\Big|_{\text{direct path}}=\operatorname{diag}\left(f_T\odot f_{T-1}\odot\cdots\odot f_{k+1}\right)"></div>

<p>
  This is not a guarantee yet. If the forget gates are around 0.5, the product of fifty such numbers is <span class="math-inline" data-tex="10^{-15}"></span>, which is worse than in the RNN. Long memory appears only if the network keeps <span class="math-inline" data-tex="f\approx1"></span> in the memory coordinates that hold the needed feature. Below are the real gradients from the experiment of Part 1 at length 50: the norm <span class="math-inline" data-tex="\partial\mathcal L/\partial h_k"></span> for the RNN and <span class="math-inline" data-tex="\partial\mathcal L/\partial c_k"></span> for the LSTM, both as a share of the value at the last time step.
</p>

<div class="slider-stage" id="grStage">
<div class="slider-grid">
<div class="stage-figure">
<svg id="grSvg" viewBox="0 0 680 420" role="img" aria-label="Gradient norm by time step back for the RNN and the LSTM before and after training"><line x1="70" y1="360" x2="650" y2="360" class="ls-grid"/><foreignObject x="22" y="348" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-10}"></div></foreignObject><line x1="70" y1="328" x2="650" y2="328" class="ls-grid"/><foreignObject x="22" y="316" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-9}"></div></foreignObject><line x1="70" y1="296" x2="650" y2="296" class="ls-grid"/><foreignObject x="22" y="284" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-8}"></div></foreignObject><line x1="70" y1="264" x2="650" y2="264" class="ls-grid"/><foreignObject x="22" y="252" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-7}"></div></foreignObject><line x1="70" y1="232" x2="650" y2="232" class="ls-grid"/><foreignObject x="22" y="220" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-6}"></div></foreignObject><line x1="70" y1="200" x2="650" y2="200" class="ls-grid"/><foreignObject x="22" y="188" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-5}"></div></foreignObject><line x1="70" y1="168" x2="650" y2="168" class="ls-grid"/><foreignObject x="22" y="156" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-4}"></div></foreignObject><line x1="70" y1="136" x2="650" y2="136" class="ls-grid"/><foreignObject x="22" y="124" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-3}"></div></foreignObject><line x1="70" y1="104" x2="650" y2="104" class="ls-grid"/><foreignObject x="22" y="92" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-2}"></div></foreignObject><line x1="70" y1="72" x2="650" y2="72" class="ls-grid"/><foreignObject x="22" y="60" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="10^{-1}"></div></foreignObject><line x1="70" y1="40" x2="650" y2="40" class="ls-grid"/><foreignObject x="22" y="28" width="44" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:13px;color:#5E5850" data-tex="1"></div></foreignObject><line x1="70" y1="360" x2="650" y2="360" class="ls-axis"/><line x1="70" y1="40" x2="70" y2="360" class="ls-axis"/><text x="650" y="404" text-anchor="end" class="ls-cap">time step t (1 = first token, 50 = answer)</text><text x="70" y="26" text-anchor="start" class="ls-cap">gradient norm, share of the last time step</text><text x="70" y="380" text-anchor="middle" class="ls-tick">1</text><text x="176.53" y="380" text-anchor="middle" class="ls-tick">10</text><text x="294.9" y="380" text-anchor="middle" class="ls-tick">20</text><text x="413.27" y="380" text-anchor="middle" class="ls-tick">30</text><text x="531.63" y="380" text-anchor="middle" class="ls-tick">40</text><text x="650" y="380" text-anchor="middle" class="ls-tick">50</text><path id="gl_rnn" fill="none" stroke="#C30B0A" stroke-width="3.2" stroke-linejoin="round"/><path id="gl_lstm1" fill="none" stroke="#8FB3DC" stroke-width="3.2" stroke-linejoin="round"/><path id="gl_lstm3" fill="none" stroke="#3576C0" stroke-width="3.2" stroke-linejoin="round"/><rect x="96" y="272" width="22" height="5" fill="#C30B0A"/><foreignObject x="126" y="263" width="260" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#111111;font-weight:400"><span>RNN: <span data-tex="\|\partial L/\partial h\|"></span></span></div></foreignObject><rect x="96" y="296" width="22" height="5" fill="#8FB3DC"/><foreignObject x="126" y="287" width="260" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#111111;font-weight:400"><span>LSTM, <span data-tex="b_f=1"></span>: <span data-tex="\|\partial L/\partial c\|"></span></span></div></foreignObject><rect x="96" y="320" width="22" height="5" fill="#3576C0"/><foreignObject x="126" y="311" width="260" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit" style="font-size:13.5px;color:#111111;font-weight:400"><span>LSTM, <span data-tex="b_f=3"></span>: <span data-tex="\|\partial L/\partial c\|"></span></span></div></foreignObject></svg>
</div>
<div class="slider-panel">
<div class="range-label">state of the network</div>
<div class="toggle-row"><button type="button" data-ph="init" aria-pressed="true">before training</button><button type="button" data-ph="trained" aria-pressed="false">after</button></div>
<div id="grK1" class="live-number small" style="color:#C30B0A"></div>
<div class="live-caption">RNN: share of the gradient that reached the first token</div>
<div id="grK3" class="live-number small"></div>
<div class="live-caption">LSTM with b<sub>f</sub> = 3: the same along the memory line</div>
<div id="grNote" class="live-caption"></div>
</div>
</div>
</div>
<p class="stage-hint">The first token of the sequence is on the left, and the last time step, where the loss is computed, is on the right. The plot shows real gradients averaged over 256 sequences of length 50.</p>
<script>
(function () {
  var D = {"rnn_init": [-13.28, -12.965, -12.67, -12.437, -12.248, -12.092, -11.9, -11.573, -11.185, -10.816, -10.495, -10.225, -10.007, -9.834, -9.69, -9.461, -9.089, -8.689, -8.333, -8.032, -7.773, -7.57, -7.414, -7.27, -7.003, -6.601, -6.204, -5.865, -5.567, -5.322, -5.134, -4.994, -4.844, -4.529, -4.111, -3.727, -3.397, -3.115, -2.887, -2.712, -2.592, -2.42, -2.037, -1.614, -1.239, -0.937, -0.66, -0.5, -0.185, 0.0], "rnn_trained": [-8.028, -7.804, -7.631, -7.465, -7.298, -7.131, -6.964, -6.798, -6.631, -6.464, -6.297, -6.131, -5.964, -5.798, -5.632, -5.465, -5.298, -5.132, -4.965, -4.799, -4.631, -4.465, -4.298, -4.131, -3.964, -3.798, -3.631, -3.465, -3.298, -3.134, -2.968, -2.801, -2.635, -2.469, -2.304, -2.138, -1.973, -1.807, -1.645, -1.483, -1.32, -1.154, -0.993, -0.84, -0.692, -0.534, -0.374, -0.236, -0.141, 0.0], "lstm1_init": [-4.443, -4.38, -4.315, -4.247, -4.176, -4.106, -4.033, -3.96, -3.886, -3.813, -3.741, -3.668, -3.595, -3.523, -3.451, -3.379, -3.308, -3.237, -3.167, -3.097, -3.029, -2.96, -2.891, -2.823, -2.756, -2.689, -2.622, -2.556, -2.491, -2.426, -2.36, -2.294, -2.228, -2.16, -2.091, -2.019, -1.944, -1.865, -1.78, -1.688, -1.589, -1.482, -1.369, -1.251, -1.126, -0.998, -0.866, -0.731, -0.593, -0.447], "lstm1_trained": [-11.18, -10.973, -10.763, -10.55, -10.337, -10.127, -9.911, -9.697, -9.48, -9.266, -9.053, -8.84, -8.624, -8.41, -8.197, -7.984, -7.77, -7.557, -7.345, -7.13, -6.921, -6.707, -6.494, -6.281, -6.069, -5.856, -5.646, -5.434, -5.228, -5.02, -4.803, -4.595, -4.385, -4.173, -3.961, -3.75, -3.539, -3.328, -3.113, -2.896, -2.678, -2.455, -2.229, -1.997, -1.759, -1.516, -1.268, -1.014, -0.756, -0.51], "lstm3_init": [-1.518, -1.546, -1.571, -1.591, -1.607, -1.619, -1.627, -1.633, -1.637, -1.639, -1.639, -1.637, -1.634, -1.63, -1.625, -1.619, -1.611, -1.603, -1.593, -1.581, -1.569, -1.556, -1.541, -1.525, -1.508, -1.49, -1.47, -1.449, -1.427, -1.405, -1.381, -1.357, -1.331, -1.305, -1.278, -1.25, -1.221, -1.192, -1.162, -1.132, -1.101, -1.07, -1.038, -1.006, -0.973, -0.941, -0.907, -0.873, -0.838, -0.801], "lstm3_trained": [-5.551, -5.495, -5.42, -5.359, -5.31, -5.269, -5.232, -5.199, -5.168, -5.139, -5.112, -5.085, -5.059, -5.034, -5.009, -4.984, -4.959, -4.935, -4.911, -4.886, -4.863, -4.838, -4.815, -4.791, -4.767, -4.743, -4.719, -4.695, -4.672, -4.648, -4.624, -4.6, -4.577, -4.553, -4.529, -4.506, -4.482, -4.458, -4.435, -4.411, -4.387, -4.364, -4.34, -4.316, -4.293, -4.269, -4.246, -4.22, -4.213, -4.074]}, I = {"f_mean3": 0.9802508354187012, "f_unit3": 0.9995831774205578, "f_unit3_min": 0.9988524913787842, "f_init": 0.9500448107719421, "f_init1": 0.7247270941734314, "acc": {"rnn": 0.4880000054836273, "lstm1": 0.47850000858306885, "lstm3": 1.0}};
  var root = document.getElementById('grStage'); if (!root) return;
  function X(k) { return 650 - k / 49 * 580; }
  function Y(e) { e = Math.max(-10.3, Math.min(0.3, e)); return 360 - (e + 10) / 10 * 320; }
  function sci(e) { var v = Math.pow(10, e); if (v >= 0.01) return v.toFixed(2).replace('.', '.'); var p = Math.floor(e), m = Math.pow(10, e - p); return m.toFixed(1).replace('.', '.') + '·10' + String(p).replace('-', '⁻').replace(/[0-9]/g, function (c) { return '⁰¹²³⁴⁵⁶⁷⁸⁹'[+c]; }); }
  function pct(v) { return (v * 100).toFixed(1).replace('.', '.') + ' %'; }
  function draw(ph) {
    ['rnn', 'lstm1', 'lstm3'].forEach(function (m) {
      var a = D[m + '_' + ph], d = '';
      for (var t = 0; t < a.length; t++) { var k = a.length - 1 - t; d += (t ? 'L' : 'M') + X(k).toFixed(1) + ' ' + Y(a[t]).toFixed(1) + ' '; }
      document.getElementById('gl_' + m).setAttribute('d', d);
    });
    document.getElementById('grK1').textContent = sci(D['rnn_' + ph][0]);
    document.getElementById('grK3').textContent = sci(D['lstm3_' + ph][0]);
    document.getElementById('grNote').innerHTML = ph === 'init'
      ? 'Before training the forget gates average ' + I.f_init1.toFixed(2).replace('.', '.') + ' at b<sub>f</sub> = 1 and ' + I.f_init.toFixed(2).replace('.', '.') + ' at b<sub>f</sub> = 3.'
      : 'Accuracy after training: RNN ' + pct(I.acc.rnn) + ', LSTM (b<sub>f</sub> = 1) ' + pct(I.acc.lstm1) + ', LSTM (b<sub>f</sub> = 3) ' + pct(I.acc.lstm3) + '. The forget gate of the coordinate that stores the answer averages ' + I.f_unit3.toFixed(4).replace('.', '.') + '.';
    root.querySelectorAll('[data-ph]').forEach(function (b) { b.setAttribute('aria-pressed', String(b.dataset.ph === ph)); });
  }
  root.querySelectorAll('[data-ph]').forEach(function (b) { b.addEventListener('click', function () { draw(b.dataset.ph); }); });
  draw('init');
})();
</script>

<p>
  Before training this share of the last time step’s gradient reaches the first token: 5.3·10⁻¹⁴ in the RNN, and in the LSTM 3.6·10⁻⁵ with bias 1 and 3.0·10⁻² with bias 3. This decides the outcome of the experiment: the network can learn the connection between the answer and the first token only if the gradient from this connection reaches the weights.
</p>

<p>
  After training, the LSTM with bias 3 keeps the forget gate of the memory coordinate that holds the first token at 0.9996 on average (minimum 0.9989), and the gradient along the memory changes only by a factor of 30 from the last time step to the first. The whole blue line lies low, though: at the last time step almost all of the gradient goes to <span class="math-inline" data-tex="h"></span> rather than <span class="math-inline" data-tex="c"></span>. Look at the slope, not the height. In the RNN after training the gradient still falls by a factor of 1.1·10⁸ over 50 time steps. In the LSTM with bias 1 the forget gates average 0.51 after training, less than at the start, and the gradient fades faster than in the RNN.
</p>

### The forget gate bias

<p>
  While the gate weights are small, <span class="math-inline" data-tex="f\approx\sigma(b_f)"></span>. This gives a simple trick, proposed by Gers et al. in 2000 and confirmed by Jozefowicz et al. in 2015: initialize <span class="math-inline" data-tex="b_f"></span> to one or more, so that the gates let most of the memory through from the first training step. In PyTorch the default biases are random and close to zero, that is, <span class="math-inline" data-tex="f\approx0.5"></span>. You have to set the bias yourself, as in the code of Part 8.
</p>

<div class="worked-example">
<div class="worked-label">How much of the gradient survives to the first token at T = 50</div>
<div class="worked-trace">
<div class="worked-trace-row"><div class="worked-trace-name">formula</div><div class="math-display worked-trace-math" data-tex="f=\sigma(b_f),\qquad \text{after 49 time steps: } f^{49}"></div><div class="worked-trace-note">while the gate weights are small, f ≈ σ(b_f)</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">b_f = 0</div><div class="math-display worked-trace-math" data-tex="\sigma(0)=0.5,\qquad 0.5^{49}=1.8\cdot10^{-15}"></div><div class="worked-trace-note">default bias</div></div>
<div class="worked-trace-row"><div class="worked-trace-name">b_f = 1</div><div class="math-display worked-trace-math" data-tex="\sigma(1)=0.7311,\qquad 0.7311^{49}=2.2\cdot10^{-7}"></div><div class="worked-trace-note"></div></div>
<div class="worked-trace-row"><div class="worked-trace-name">b_f = 3</div><div class="math-display worked-trace-math" data-tex="\sigma(3)=0.9526,\qquad 0.9526^{49}=0.0925"></div><div class="worked-trace-note">400 thousand times more</div></div>
</div>
<p class="worked-reading">The estimate is rough: real gates depend on the input, and in the task they average 0.72 and 0.95. But it gives the right order of magnitude, and this is what the plot above shows.</p>
</div>

<div class="callout-red">
  <strong>Clipping is still needed.</strong> The memory line protects against vanishing but not against explosion: the paths through <span class="math-inline" data-tex="h"></span> and the four matrices <span class="math-inline" data-tex="W_{h\cdot}"></span> can amplify the gradient as in an RNN, and <span class="math-inline" data-tex="c_t"></span> itself is unbounded and can grow. In the experiment of Part 1, clipping by norm 1 is on for all three models.
</div>

## Part 7. Tensor shapes and one big matrix

<div class="stage" id="stageShapes" tabindex="0">
  <div class="stage-figure">
<svg id="lsS" viewBox="0 0 960 412" role="img" aria-label="LSTM tensor shapes: one multiplication by a joined matrix and splitting into four layers"><style>#lsS { font-family: Helvetica, Arial, sans-serif; }</style><defs><marker id="lsS-g" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#5E5850"/></marker><marker id="lsS-b" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#3576C0"/></marker><marker id="lsS-r" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#C30B0A"/></marker><marker id="lsS-y" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#C29E08"/></marker><marker id="lsS-n" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#73B222"/></marker></defs>
<g data-key="r1"><rect x="40" y="62" width="34" height="28" rx="0" fill="#FFFFFF" stroke="#5E5850" stroke-width="1.4"/><text x="57" y="81" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0</text><rect x="74" y="62" width="34" height="28" rx="0" fill="#FFFFFF" stroke="#5E5850" stroke-width="1.4"/><text x="91" y="81" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">1</text><rect x="108" y="62" width="34" height="28" rx="0" fill="#FFFFFF" stroke="#5E5850" stroke-width="1.4"/><text x="125" y="81" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0</text><rect x="142" y="62" width="34" height="28" rx="0" fill="#FFFFFF" stroke="#5E5850" stroke-width="1.4"/><text x="159" y="81" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">0</text><foreignObject x="78" y="33" width="60" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111" data-tex="x_2"></div></foreignObject><text x="108" y="112" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">you · [1 × 4]</text><text x="214" y="84" font-size="28" fill="#111111" text-anchor="middle" font-weight="400">·</text><rect x="240" y="32" width="34" height="22" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.2"/><rect x="274" y="32" width="34" height="22" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.2"/><rect x="308" y="32" width="34" height="22" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.2"/><rect x="342" y="32" width="34" height="22" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.2"/><rect x="376" y="32" width="34" height="22" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.2"/><rect x="410" y="32" width="34" height="22" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.2"/><rect x="444" y="32" width="34" height="22" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.2"/><rect x="478" y="32" width="34" height="22" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.2"/><rect x="240" y="54" width="34" height="22" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.2"/><rect x="274" y="54" width="34" height="22" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.2"/><rect x="308" y="54" width="34" height="22" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.2"/><rect x="342" y="54" width="34" height="22" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.2"/><rect x="376" y="54" width="34" height="22" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.2"/><rect x="410" y="54" width="34" height="22" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.2"/><rect x="444" y="54" width="34" height="22" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.2"/><rect x="478" y="54" width="34" height="22" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.2"/><rect x="240" y="76" width="34" height="22" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.2"/><rect x="274" y="76" width="34" height="22" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.2"/><rect x="308" y="76" width="34" height="22" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.2"/><rect x="342" y="76" width="34" height="22" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.2"/><rect x="376" y="76" width="34" height="22" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.2"/><rect x="410" y="76" width="34" height="22" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.2"/><rect x="444" y="76" width="34" height="22" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.2"/><rect x="478" y="76" width="34" height="22" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.2"/><rect x="240" y="98" width="34" height="22" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.2"/><rect x="274" y="98" width="34" height="22" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.2"/><rect x="308" y="98" width="34" height="22" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.2"/><rect x="342" y="98" width="34" height="22" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.2"/><rect x="376" y="98" width="34" height="22" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.2"/><rect x="410" y="98" width="34" height="22" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.2"/><rect x="444" y="98" width="34" height="22" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.2"/><rect x="478" y="98" width="34" height="22" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.2"/><foreignObject x="336" y="5" width="80" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111" data-tex="W_x"></div></foreignObject><text x="376" y="138" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">[4 × 8] · columns i, f, g, o</text><text x="540" y="84" font-size="24" fill="#111111" text-anchor="middle" font-weight="400">=</text><rect x="572" y="62" width="34" height="28" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.4"/><rect x="606" y="62" width="34" height="28" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.4"/><rect x="640" y="62" width="34" height="28" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.4"/><rect x="674" y="62" width="34" height="28" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.4"/><rect x="708" y="62" width="34" height="28" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.4"/><rect x="742" y="62" width="34" height="28" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.4"/><rect x="776" y="62" width="34" height="28" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.4"/><rect x="810" y="62" width="34" height="28" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.4"/><foreignObject x="608" y="33" width="200" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111" data-tex="x_2W_x"></div></foreignObject><text x="708" y="112" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">[1 × 8]</text></g>
<g data-key="r2"><rect x="40" y="186" width="50" height="28" rx="0" fill="#FFFFFF" stroke="#5E5850" stroke-width="1.4"/><rect x="90" y="186" width="50" height="28" rx="0" fill="#FFFFFF" stroke="#5E5850" stroke-width="1.4"/><foreignObject x="60" y="157" width="60" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111" data-tex="h_1"></div></foreignObject><text x="90" y="236" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">[1 × 2]</text><text x="214" y="206" font-size="28" fill="#111111" text-anchor="middle" font-weight="400">·</text><rect x="240" y="178" width="34" height="22" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.2"/><rect x="274" y="178" width="34" height="22" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.2"/><rect x="308" y="178" width="34" height="22" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.2"/><rect x="342" y="178" width="34" height="22" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.2"/><rect x="376" y="178" width="34" height="22" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.2"/><rect x="410" y="178" width="34" height="22" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.2"/><rect x="444" y="178" width="34" height="22" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.2"/><rect x="478" y="178" width="34" height="22" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.2"/><rect x="240" y="200" width="34" height="22" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.2"/><rect x="274" y="200" width="34" height="22" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.2"/><rect x="308" y="200" width="34" height="22" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.2"/><rect x="342" y="200" width="34" height="22" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.2"/><rect x="376" y="200" width="34" height="22" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.2"/><rect x="410" y="200" width="34" height="22" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.2"/><rect x="444" y="200" width="34" height="22" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.2"/><rect x="478" y="200" width="34" height="22" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.2"/><foreignObject x="336" y="151" width="80" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#111111" data-tex="W_h"></div></foreignObject><text x="376" y="240" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">[2 × 8]</text><text x="540" y="206" font-size="24" fill="#111111" text-anchor="middle" font-weight="400">=</text><rect x="572" y="186" width="34" height="28" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.4"/><rect x="606" y="186" width="34" height="28" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.4"/><rect x="640" y="186" width="34" height="28" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.4"/><rect x="674" y="186" width="34" height="28" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.4"/><rect x="708" y="186" width="34" height="28" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.4"/><rect x="742" y="186" width="34" height="28" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.4"/><rect x="776" y="186" width="34" height="28" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.4"/><rect x="810" y="186" width="34" height="28" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.4"/><foreignObject x="608" y="157" width="200" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111" data-tex="h_1W_h"></div></foreignObject><text x="708" y="236" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">[1 × 8]</text></g>
<g data-key="r3"><text x="240" y="296" font-size="13.5" fill="#5E5850" text-anchor="start" font-weight="400">sum of two rows and the bias</text><foreignObject x="533" y="276" width="30" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:17px;color:#111111" data-tex="a"></div></foreignObject><rect x="572" y="276" width="34" height="28" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.4"/><rect x="606" y="276" width="34" height="28" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.4"/><rect x="640" y="276" width="34" height="28" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.4"/><rect x="674" y="276" width="34" height="28" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.4"/><rect x="708" y="276" width="34" height="28" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.4"/><rect x="742" y="276" width="34" height="28" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.4"/><rect x="776" y="276" width="34" height="28" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.4"/><rect x="810" y="276" width="34" height="28" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.4"/><text x="708" y="324" font-size="12.5" fill="#5E5850" text-anchor="middle" font-weight="400">[1 × 8]</text></g>
<g data-key="r4"><foreignObject x="34" y="333" width="40" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#8C7106" data-tex="i_2"></div></foreignObject><foreignObject x="77" y="334" width="50" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="40" y="362" width="44" height="28" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.4"/><rect x="84" y="362" width="44" height="28" rx="0" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.4"/><foreignObject x="184" y="333" width="40" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#C30B0A" data-tex="f_2"></div></foreignObject><foreignObject x="227" y="334" width="50" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="190" y="362" width="44" height="28" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.4"/><rect x="234" y="362" width="44" height="28" rx="0" fill="#FFF4F4" stroke="#C30B0A" stroke-width="1.4"/><foreignObject x="334" y="333" width="40" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#3576C0" data-tex="g_2"></div></foreignObject><foreignObject x="377" y="334" width="50" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850" data-tex="\tanh"></div></foreignObject><rect x="340" y="362" width="44" height="28" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.4"/><rect x="384" y="362" width="44" height="28" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.4"/><foreignObject x="484" y="333" width="40" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#73B222" data-tex="o_2"></div></foreignObject><foreignObject x="527" y="334" width="50" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:14px;color:#5E5850" data-tex="\sigma"></div></foreignObject><rect x="490" y="362" width="44" height="28" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.4"/><rect x="534" y="362" width="44" height="28" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.4"/></g>
<g data-key="r5"><foreignObject x="654" y="333" width="40" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#2A5E9B" data-tex="c_2"></div></foreignObject><rect x="660" y="362" width="44" height="28" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.4"/><rect x="704" y="362" width="44" height="28" rx="0" fill="#F0F6FC" stroke="#3576C0" stroke-width="1.4"/><foreignObject x="794" y="333" width="40" height="26"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:16px;color:#5A8C1C" data-tex="h_2"></div></foreignObject><rect x="800" y="362" width="44" height="28" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.4"/><rect x="844" y="362" width="44" height="28" rx="0" fill="#F0FAF0" stroke="#73B222" stroke-width="1.4"/></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="r1 r2 r3 r4 r5" data-focus="r1 r2">
      <div class="step-kicker">Step 1 · the big picture</div>
      <h4>Four layers in one matrix</h4>
      <div class="math-display" data-tex="A=X_tW_x+H_{t-1}W_h+b,\qquad W_x\in\mathbb R^{E\times 4H},\quad W_h\in\mathbb R^{H\times 4H}"></div><p>Instead of four matrices <span class="math-inline" data-tex="W_{xi}, W_{xf}, W_{xg}, W_{xo}"></span> of size <span class="math-inline" data-tex="[E\times H]"></span>, they are joined column-wise into one, <span class="math-inline" data-tex="W_x"></span> of size <span class="math-inline" data-tex="[E\times 4H]"></span>. <span class="math-inline" data-tex="W_h"></span> and the biases are joined the same way. Then a whole time step needs two matrix multiplications and one addition instead of eight small multiplications. On a GPU this is noticeably faster. The numbers in the step formulas come from the second time step of our example.</p>
    </div>
    <div class="step-panel" data-on="r1" data-focus="r1">
      <div class="step-kicker">Step 2 · input</div>
      <h4><span class="math-inline" data-tex="x_2W_x"></span>: a row of length <span class="math-inline" data-tex="4H"></span></h4>
      <div class="math-display" data-tex="\begin{gathered}x_2W_x\in\mathbb R^{1\times8}\\=\left(0.5;\ -0.2;\ -0.4;\ 0.5;\ 0.2;\ 0.9;\ 0.1;\ -0.3\right)\end{gathered}"></div><p>The row <span class="math-inline" data-tex="x_2"></span> has shape <span class="math-inline" data-tex="[1\times4]"></span>, <span class="math-inline" data-tex="W_x"></span> has shape <span class="math-inline" data-tex="[4\times8]"></span>, and the product has shape <span class="math-inline" data-tex="[1\times 8]"></span>. The one-hot vector of the word you picks the second row of <span class="math-inline" data-tex="W_x"></span>, that is, the second rows of all four matrices one after another: <span class="math-inline" data-tex="(0.5;\,-0.2)"></span> from <span class="math-inline" data-tex="W_{xi}"></span>, <span class="math-inline" data-tex="(-0.4;\,0.5)"></span> from <span class="math-inline" data-tex="W_{xf}"></span>, and so on.</p>
    </div>
    <div class="step-panel" data-on="r2" data-focus="r2">
      <div class="step-kicker">Step 3 · memory</div>
      <h4><span class="math-inline" data-tex="h_1W_h"></span>: the same length <span class="math-inline" data-tex="4H"></span></h4>
      <div class="math-display" data-tex="\begin{gathered}h_1W_h\in\mathbb R^{1\times8}\\=\left(0.020;\ -0.066;\ 0.086;\ -0.014;\ 0.056;\ -0.115;\ -0.066;\ 0.020\right)\end{gathered}"></div><p>The row <span class="math-inline" data-tex="h_1"></span> has shape <span class="math-inline" data-tex="[1\times2]"></span>, <span class="math-inline" data-tex="W_h"></span> has shape <span class="math-inline" data-tex="[2\times 8]"></span>. The result is again <span class="math-inline" data-tex="[1\times 8]"></span>, so it can be added to <span class="math-inline" data-tex="x_2W_x"></span> elementwise. In a batch of <span class="math-inline" data-tex="B"></span> sequences all the rows become matrices <span class="math-inline" data-tex="[B\times\ldots]"></span>, and the shapes of the weights do not change.</p>
    </div>
    <div class="step-panel" data-on="r1 r2 r3" data-focus="r3">
      <div class="step-kicker">Step 4 · sum</div>
      <h4>The pre-activations of all layers at once</h4>
      <div class="math-display" data-tex="\begin{gathered}a=x_2W_x+h_1W_h+b\\=\left(0.520;\ -0.266;\ 0.686;\ 1.486;\ 0.356;\ 0.685;\ 0.034;\ -0.280\right)\end{gathered}"></div><p>Add the two rows and the bias to get <span class="math-inline" data-tex="a"></span> of length 8. The first two coordinates belong to the input gate, the next two to the forget gate, then come the candidate and the output gate.</p>
    </div>
    <div class="step-panel" data-on="r3 r4" data-focus="r4">
      <div class="step-kicker">Step 5 · splitting</div>
      <h4>Cut into four pieces of length <span class="math-inline" data-tex="H"></span></h4>
      <div class="math-display" data-tex="\begin{gathered}i_2=\sigma\left(a[0{:}2]\right)=\left(0.6271;\ 0.4340\right)\\f_2=\sigma\left(a[2{:}4]\right)=\left(0.6650;\ 0.8155\right)\\g_2=\tanh\left(a[4{:}6]\right)=\left(0.3414;\ 0.5944\right)\\o_2=\sigma\left(a[6{:}8]\right)=\left(0.5086;\ 0.4304\right)\end{gathered}"></div><p>The row <span class="math-inline" data-tex="a"></span> is cut into four pieces of length <span class="math-inline" data-tex="H"></span>, and each piece gets its own function: the sigmoid for the three gates and <span class="math-inline" data-tex="\tanh"></span> for the candidate. The values match what we computed with separate matrices: joining does not change the arithmetic.</p>
    </div>
    <div class="step-panel" data-on="r4 r5" data-focus="r5">
      <div class="step-kicker">Step 6 · output</div>
      <h4><span class="math-inline" data-tex="c_2"></span> and <span class="math-inline" data-tex="h_2"></span> have shape <span class="math-inline" data-tex="[B\times H]"></span></h4>
      <div class="math-display" data-tex="\begin{gathered}c_2=f_2\odot c_1+i_2\odot g_2=\left(0.4193;\ 0.0147\right)\\h_2=o_2\odot\tanh c_2=\left(0.2015;\ 0.0063\right)\end{gathered}"></div><p>Only elementwise operations follow, and the shapes do not change: <span class="math-inline" data-tex="c_2"></span> and <span class="math-inline" data-tex="h_2"></span> stay rows of length <span class="math-inline" data-tex="H"></span>, or matrices <span class="math-inline" data-tex="[B\times H]"></span> in a batch.</p>
    </div>
    <div class="step-panel" data-on="r1 r2 r3 r4 r5" data-focus="">
      <div class="step-kicker">Step 7 · PyTorch</div>
      <h4>How it is stored in nn.LSTM</h4>
      <div class="math-display" data-tex="\begin{gathered}\texttt{weight\_ih\_l0}=W_x^{\top}\in\mathbb R^{4H\times E},\qquad \texttt{weight\_hh\_l0}=W_h^{\top}\in\mathbb R^{4H\times H}\\b=\texttt{bias\_ih\_l0}+\texttt{bias\_hh\_l0}\in\mathbb R^{4H}\end{gathered}"></div><p>PyTorch stores weights as <code>[output × input]</code>, so <code>weight_ih_l0</code> holds <span class="math-inline" data-tex="W_x^{\top}"></span> of shape <span class="math-inline" data-tex="[4H\times E]"></span>. The order of the blocks along the rows is i, f, g, o. There are two biases, <code>bias_ih_l0</code> and <code>bias_hh_l0</code>, and the formula uses their sum. You need this to load your own weights into <code>nn.LSTM</code>; the code in Part 8 does exactly that.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Switch steps with the buttons or the ← → keys when the scene is in focus.</p>

<div class="lstm-table"><table class="shape-table">
  <tr><th>tensor</th><th>shape</th><th>in the example</th></tr>
  <tr><td><span class="math-inline" data-tex="X_t"></span>: batch of tokens at time step <span class="math-inline" data-tex="t"></span></td><td><span class="math-inline" data-tex="[B\times E]"></span></td><td><span class="math-inline" data-tex="[1\times4]"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="H_{t-1},\ C_{t-1}"></span></td><td><span class="math-inline" data-tex="[B\times H]"></span></td><td><span class="math-inline" data-tex="[1\times2]"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="W_x = [W_{xi}\,|\,W_{xf}\,|\,W_{xg}\,|\,W_{xo}]"></span></td><td><span class="math-inline" data-tex="[E\times4H]"></span></td><td><span class="math-inline" data-tex="[4\times8]"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="W_h"></span></td><td><span class="math-inline" data-tex="[H\times4H]"></span></td><td><span class="math-inline" data-tex="[2\times8]"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="b"></span></td><td><span class="math-inline" data-tex="[4H]"></span></td><td><span class="math-inline" data-tex="[8]"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="A = X_tW_x + H_{t-1}W_h + b"></span></td><td><span class="math-inline" data-tex="[B\times4H]"></span></td><td><span class="math-inline" data-tex="[1\times8]"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="I, F, G, O"></span>: pieces of <span class="math-inline" data-tex="A"></span> after the activations</td><td><span class="math-inline" data-tex="[B\times H]"></span></td><td><span class="math-inline" data-tex="[1\times2]"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="C_t,\ H_t"></span></td><td><span class="math-inline" data-tex="[B\times H]"></span></td><td><span class="math-inline" data-tex="[1\times2]"></span></td></tr>
  <tr><td><span class="math-inline" data-tex="W_{hy}"></span>, <span class="math-inline" data-tex="b_y"></span>: output layer</td><td><span class="math-inline" data-tex="[H\times V]"></span>, <span class="math-inline" data-tex="[V]"></span></td><td><span class="math-inline" data-tex="[2\times4]"></span>, <span class="math-inline" data-tex="[4]"></span></td></tr>
</table></div>

<p>
  The cell has <span class="math-inline" data-tex="4(EH + H^2 + H)"></span> parameters: four layers, each with two matrices and a bias. In the example it is <span class="math-inline" data-tex="4\cdot(8+4+2) = 56"></span>, plus the output layer <span class="math-inline" data-tex="2\cdot4+4 = 12"></span>, 68 in total. An RNN of the same size had <span class="math-inline" data-tex="8+4+2+12 = 26"></span>. PyTorch stores two biases, so <code>nn.LSTM</code> will report <span class="math-inline" data-tex="4(EH + H^2 + 2H)"></span>.
</p>

<div class="slider-stage" id="pmStage">
<div class="slider-grid">
<div class="stage-figure">
<svg id="pmSvg" viewBox="0 0 680 420" role="img" aria-label="Number of parameters in RNN, GRU and LSTM cells"><line x1="70" y1="360" x2="650" y2="360" class="ls-grid"/><line x1="70" y1="285" x2="650" y2="285" class="ls-grid"/><line x1="70" y1="210" x2="650" y2="210" class="ls-grid"/><line x1="70" y1="135" x2="650" y2="135" class="ls-grid"/><line x1="70" y1="60" x2="650" y2="60" class="ls-grid"/><line x1="70" y1="360" x2="650" y2="360" class="ls-axis"/><text x="70" y="26" class="ls-cap">parameters per cell, E = H</text><rect id="pb_rnn" x="130" width="120" fill="#C30B0A" opacity="0.85" rx="4"/><text x="190" y="384" text-anchor="middle" font-size="15" font-weight="800" fill="#111" font-family="Helvetica, Arial, sans-serif">RNN</text><text id="pt_rnn" x="190" text-anchor="middle" font-size="15" font-weight="700" fill="#111" font-family="Helvetica, Arial, sans-serif"></text><foreignObject x="105" y="388" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#5E5850" data-tex="EH+H^2+H"></div></foreignObject><rect id="pb_gru" x="310" width="120" fill="#C29E08" opacity="0.85" rx="4"/><text x="370" y="384" text-anchor="middle" font-size="15" font-weight="800" fill="#111" font-family="Helvetica, Arial, sans-serif">GRU</text><text id="pt_gru" x="370" text-anchor="middle" font-size="15" font-weight="700" fill="#111" font-family="Helvetica, Arial, sans-serif"></text><foreignObject x="285" y="388" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#5E5850" data-tex="3(EH+H^2+H)"></div></foreignObject><rect id="pb_lstm" x="490" width="120" fill="#3576C0" opacity="0.85" rx="4"/><text x="550" y="384" text-anchor="middle" font-size="15" font-weight="800" fill="#111" font-family="Helvetica, Arial, sans-serif">LSTM</text><text id="pt_lstm" x="550" text-anchor="middle" font-size="15" font-weight="700" fill="#111" font-family="Helvetica, Arial, sans-serif"></text><foreignObject x="465" y="388" width="170" height="24"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:12.5px;color:#5E5850" data-tex="4(EH+H^2+H)"></div></foreignObject></svg>
</div>
<div class="slider-panel">
<label class="range-label" for="pmH">state size <span style="text-transform:none">H</span></label>
<input id="pmH" type="range" min="0" max="8" step="1" value="4">
<div id="pmHv" class="live-number small">256</div>
<div class="live-caption">input of the same size: E = H</div>
<div id="pmL" class="live-number" style="color:#3576C0"></div>
<div class="live-caption">parameters in the LSTM, exactly four times more than in the RNN</div>
<div id="pmT" class="live-caption"></div>
</div>
</div>
</div>
<p class="stage-hint">All bars share one scale. The ratio 1 : 3 : 4 does not depend on H: GRU has three layers, LSTM has four.</p>
<script>
(function () {
  var r = document.getElementById('pmH'); if (!r) return;
  var HS = [16, 32, 64, 128, 256, 512, 768, 1024, 2048];
  function sp(n) { return String(n).replace(/\B(?=(\d{3})+(?!\d))/g, ' '); }
  function draw() {
    var H = HS[+r.value], E = H, base = E * H + H * H + H;
    var v = { rnn: base, gru: 3 * base, lstm: 4 * base }, mx = 4 * base;
    ['rnn', 'gru', 'lstm'].forEach(function (k) {
      var h = v[k] / mx * 290, b = document.getElementById('pb_' + k), t = document.getElementById('pt_' + k);
      b.setAttribute('y', 360 - h); b.setAttribute('height', h); t.setAttribute('y', 352 - h); t.textContent = sp(v[k]);
    });
    document.getElementById('pmHv').textContent = H;
    document.getElementById('pmL').textContent = sp(4 * base);
    document.getElementById('pmT').innerHTML = 'Multiplications per time step in the LSTM ≈ ' + sp(4 * (E * H + H * H)) + ', also four times more than in the RNN.';
  }
  r.addEventListener('input', draw); draw();
})();
</script>

## Part 8. Code: three versions of one LSTM

<p>
  All three versions compute the same network on the same sentence and print the same numbers: the loss 1.4202, the gradients, and the loss 1.3606 after one SGD step with <span class="math-inline" data-tex="\eta = 0.5"></span>.
</p>

### Version 1. NumPy functions: forward and BPTT by hand

<p>
  Each layer is stored as a separate matrix, as in the formulas of the article. The function <code>backward</code> repeats the six lines from Part 5: two streams <code>dh</code> and <code>dc</code>, four pre-activation gradients, summation over the time steps. At the end come a central difference check and one descent step.
</p>

```python
import numpy as np

# Sentence: at each time step we predict the next word.
vocab = ["<BOS>", "you", "will", "pass"]
idx = {w: i for i, w in enumerate(vocab)}
inp = ["<BOS>", "you", "will"]
tgt = ["you", "will", "pass"]
X = np.eye(4)[[idx[w] for w in inp]]          # (T, E) = (3, 4)
Y = np.eye(4)[[idx[w] for w in tgt]]          # (T, V) = (3, 4)
T = len(inp)

# Weights from the article. The candidate g and the output layer come from the RNN article.
P = {
    "Wx": {"i": [[0.3, 0.6], [0.5, -0.2], [0.4, 0.1], [-0.3, 0.2]],
           "f": [[0.2, -0.3], [-0.4, 0.5], [0.6, 0.1], [0.1, -0.2]],
           "g": [[0.5, -0.4], [0.2, 0.9], [-0.6, 0.3], [0.7, 0.1]],
           "o": [[0.4, 0.2], [0.1, -0.3], [-0.2, 0.5], [0.3, 0.4]]},
    "Wh": {"i": [[0.2, -0.1], [0.1, 0.3]], "f": [[0.3, 0.1], [-0.2, 0.2]],
           "g": [[0.4, -0.2], [0.1, 0.5]], "o": [[-0.1, 0.2], [0.3, 0.1]]},
    "b": {"i": [0, 0], "f": [1, 1], "g": [0.1, -0.1], "o": [0, 0]},
}
P = {k: {g: np.array(v, float) for g, v in d.items()} for k, d in P.items()}
Why = np.array([[0.3, -0.5, 0.8, 0.2], [-0.7, 0.6, 0.1, 0.4]])
by = np.array([0.0, 0.1, -0.2, 0.0])
G = "ifgo"

def sigmoid(a):
    return 1 / (1 + np.exp(-a))

def forward(P, Why, by):
    h, c = np.zeros(2), np.zeros(2)
    cache, loss = [], 0.0
    for t in range(T):
        a = {k: X[t] @ P["Wx"][k] + h @ P["Wh"][k] + P["b"][k] for k in G}
        i, f, o = sigmoid(a["i"]), sigmoid(a["f"]), sigmoid(a["o"])
        g = np.tanh(a["g"])
        c_new = f * c + i * g
        h_new = o * np.tanh(c_new)
        z = h_new @ Why + by
        p = np.exp(z - z.max()); p /= p.sum()
        loss += -np.log(p @ Y[t]) / T
        cache.append(dict(h_prev=h, c_prev=c, i=i, f=f, g=g, o=o, c=c_new, h=h_new, p=p))
        h, c = h_new, c_new
    return loss, cache

def backward(P, Why, cache):
    dP = {k: {g: np.zeros_like(v) for g, v in d.items()} for k, d in P.items()}
    dWhy, dby = np.zeros_like(Why), np.zeros_like(by)
    dh_next, dc_next, f_next = np.zeros(2), np.zeros(2), np.zeros(2)
    for t in reversed(range(T)):
        s = cache[t]
        dz = (s["p"] - Y[t]) / T
        dWhy += np.outer(s["h"], dz); dby += dz
        dh = dz @ Why.T + dh_next                                # own + from time step t+1
        tc = np.tanh(s["c"])
        dc = dh * s["o"] * (1 - tc ** 2) + dc_next * f_next      # through h + along the memory line
        da = {"i": dc * s["g"] * s["i"] * (1 - s["i"]),
              "f": dc * s["c_prev"] * s["f"] * (1 - s["f"]),
              "g": dc * s["i"] * (1 - s["g"] ** 2),
              "o": dh * tc * s["o"] * (1 - s["o"])}
        for k in G:
            dP["Wx"][k] += np.outer(X[t], da[k])
            dP["Wh"][k] += np.outer(s["h_prev"], da[k])
            dP["b"][k] += da[k]
        dh_next = sum(da[k] @ P["Wh"][k].T for k in G)
        dc_next, f_next = dc, s["f"]
    return dP, dWhy, dby

loss, cache = forward(P, Why, by)
dP, dWhy, dby = backward(P, Why, cache)
print("loss:", round(loss, 4))                          # 1.4202
print("dW_xf:\n", dP["Wx"]["f"].round(4))  # rows: 0 | (-0.0062, 0.0023) | (-0.0004, -0.0002) | 0

# Gradient check by central differences.
eps, worst = 1e-6, 0.0
for k in G:
    for name in ("Wx", "Wh", "b"):
        A = P[name][k]
        for ix in np.ndindex(A.shape):
            old = A[ix]
            A[ix] = old + eps; lp, _ = forward(P, Why, by)
            A[ix] = old - eps; lm, _ = forward(P, Why, by)
            A[ix] = old
            worst = max(worst, abs((lp - lm) / (2 * eps) - dP[name][k][ix]))
print("max |analytic - numeric|: %.1e" % worst)          # 1.7e-10

# One gradient descent step.
lr = 0.5
for k in G:
    for name in ("Wx", "Wh", "b"):
        P[name][k] -= lr * dP[name][k]
Why -= lr * dWhy; by -= lr * dby
print("loss after one step:", round(forward(P, Why, by)[0], 4))  # 1.3606
```

### Version 2. A NumPy class with joined weights

<p>
  Here the four layers are joined into <span class="math-inline" data-tex="W_x"></span> of shape <span class="math-inline" data-tex="[E\times4H]"></span> and <span class="math-inline" data-tex="W_h"></span> of shape <span class="math-inline" data-tex="[H\times4H]"></span>, as in Part 7: a time step comes down to one multiplication and a split into four pieces. The numbers are the same. Then come 300 epochs of descent on this sentence: the network memorizes it almost by heart.
</p>

```python
import numpy as np

def sigmoid(a):
    return 1 / (1 + np.exp(-a))

class LSTM:
    """One LSTM cell with joined weights: the columns are the blocks i, f, g, o."""

    def __init__(self, Wx, Wh, b, Why, by):
        self.Wx, self.Wh, self.b = Wx, Wh, b          # (E, 4H), (H, 4H), (4H,)
        self.Why, self.by = Why, by                   # (H, V), (V,)
        self.H = Wh.shape[0]

    def step(self, x, h, c):
        H = self.H
        a = x @ self.Wx + h @ self.Wh + self.b        # (4H,) in one multiplication
        i, f = sigmoid(a[:H]), sigmoid(a[H:2 * H])
        g, o = np.tanh(a[2 * H:3 * H]), sigmoid(a[3 * H:])
        c = f * c + i * g
        h = o * np.tanh(c)
        return h, c, (a, i, f, g, o)

    def forward(self, X, Y):
        h, c = np.zeros(self.H), np.zeros(self.H)
        self.cache, loss = [], 0.0
        for x, y in zip(X, Y):
            h_prev, c_prev = h, c
            h, c, gates = self.step(x, h, c)
            z = h @ self.Why + self.by
            p = np.exp(z - z.max()); p /= p.sum()
            loss += -np.log(p @ y) / len(X)
            self.cache.append((x, y, h_prev, c_prev, h, c, p, gates))
        return loss

    def backward(self):
        H, T = self.H, len(self.cache)
        dWx, dWh, db = np.zeros_like(self.Wx), np.zeros_like(self.Wh), np.zeros_like(self.b)
        dWhy, dby = np.zeros_like(self.Why), np.zeros_like(self.by)
        dh_next, dc_next, f_next = np.zeros(H), np.zeros(H), np.zeros(H)
        for x, y, h_prev, c_prev, h, c, p, (a, i, f, g, o) in reversed(self.cache):
            dz = (p - y) / T
            dWhy += np.outer(h, dz); dby += dz
            dh = dz @ self.Why.T + dh_next
            tc = np.tanh(c)
            dc = dh * o * (1 - tc ** 2) + dc_next * f_next
            da = np.concatenate([dc * g * i * (1 - i), dc * c_prev * f * (1 - f),
                                 dc * i * (1 - g ** 2), dh * tc * o * (1 - o)])
            dWx += np.outer(x, da); dWh += np.outer(h_prev, da); db += da
            dh_next, dc_next, f_next = da @ self.Wh.T, dc, f
        return dWx, dWh, db, dWhy, dby

    def sgd(self, lr):
        for p, d in zip((self.Wx, self.Wh, self.b, self.Why, self.by), self.backward()):
            p -= lr * d

# The same weights as in version 1, joined by columns in the order i, f, g, o.
Wx = np.array([[0.3, 0.6, 0.2, -0.3, 0.5, -0.4, 0.4, 0.2],
               [0.5, -0.2, -0.4, 0.5, 0.2, 0.9, 0.1, -0.3],
               [0.4, 0.1, 0.6, 0.1, -0.6, 0.3, -0.2, 0.5],
               [-0.3, 0.2, 0.1, -0.2, 0.7, 0.1, 0.3, 0.4]])
Wh = np.array([[0.2, -0.1, 0.3, 0.1, 0.4, -0.2, -0.1, 0.2],
               [0.1, 0.3, -0.2, 0.2, 0.1, 0.5, 0.3, 0.1]])
b = np.array([0, 0, 1, 1, 0.1, -0.1, 0, 0], float)
Why = np.array([[0.3, -0.5, 0.8, 0.2], [-0.7, 0.6, 0.1, 0.4]])
by = np.array([0.0, 0.1, -0.2, 0.0])

X = np.eye(4)[[0, 1, 2]]    # <BOS> you will
Y = np.eye(4)[[1, 2, 3]]    # you will pass

net = LSTM(Wx, Wh, b, Why, by)
print("loss:", round(net.forward(X, Y), 4))   # 1.4202
dWx, dWh, db, *_ = net.backward()
print("db (i, f, g, o):", db.round(4))
# [ 0.0012  0.0053 -0.0065  0.0022 -0.0286 -0.1169 -0.0042  0.0124]
for epoch in range(1, 301):
    net.forward(X, Y)
    net.sgd(0.5)
    if epoch in (1, 10, 100, 300):
        print(f"epoch {epoch:3d}  loss {net.forward(X, Y):.4f}")
# epoch 1: 1.3606, epoch 10: 1.1382, epoch 100: 0.1224, epoch 300: 0.0156
```

### Version 3. PyTorch: nn.LSTM with our weights

<p>
  <code>nn.LSTM</code> computes the same cell; you only have to load the weights correctly: transpose them, keep the block order i, f, g, o, and remember that there are two biases. If <code>bias_hh_l0</code> stays trainable, both biases get the same gradient, SGD shifts their sum twice as much, and the loss after the step is 1.3542 instead of 1.3606. So the second bias is frozen here. The gradient of <code>bias_ih_l0</code> matches <span class="math-inline" data-tex="db"></span> from version 2.
</p>

```python
import torch
from torch import nn

torch.set_printoptions(precision=4, sci_mode=False)

class CharLSTM(nn.Module):
    def __init__(self, vocab_size, hidden_size):
        super().__init__()
        self.lstm = nn.LSTM(vocab_size, hidden_size, batch_first=True)
        self.out = nn.Linear(hidden_size, vocab_size)

    def forward(self, x):                 # x: (B, T, V)
        h, (h_T, c_T) = self.lstm(x)      # h: (B, T, H), outputs of all time steps
        return self.out(h)                # (B, T, V), logits

# Our joined weights (E, 4H) and (H, 4H), blocks i, f, g, o, as in version 2.
Wx = torch.tensor([[0.3, 0.6, 0.2, -0.3, 0.5, -0.4, 0.4, 0.2],
                   [0.5, -0.2, -0.4, 0.5, 0.2, 0.9, 0.1, -0.3],
                   [0.4, 0.1, 0.6, 0.1, -0.6, 0.3, -0.2, 0.5],
                   [-0.3, 0.2, 0.1, -0.2, 0.7, 0.1, 0.3, 0.4]])
Wh = torch.tensor([[0.2, -0.1, 0.3, 0.1, 0.4, -0.2, -0.1, 0.2],
                   [0.1, 0.3, -0.2, 0.2, 0.1, 0.5, 0.3, 0.1]])
b = torch.tensor([0, 0, 1, 1, 0.1, -0.1, 0, 0])
Why = torch.tensor([[0.3, -0.5, 0.8, 0.2], [-0.7, 0.6, 0.1, 0.4]])
by = torch.tensor([0.0, 0.1, -0.2, 0.0])

model = CharLSTM(4, 2)
with torch.no_grad():                     # PyTorch stores weights as [output × input]
    model.lstm.weight_ih_l0.copy_(Wx.T)   # (4H, E)
    model.lstm.weight_hh_l0.copy_(Wh.T)   # (4H, H)
    model.lstm.bias_ih_l0.copy_(b)
    model.lstm.bias_hh_l0.zero_()         # the formula uses the sum of the two biases
    model.out.weight.copy_(Why.T)
    model.out.bias.copy_(by)
model.lstm.bias_hh_l0.requires_grad_(False)  # otherwise SGD shifts the sum of biases twice

x = torch.eye(4)[[0, 1, 2]].unsqueeze(0)  # (1, 3, 4): <BOS> you will
y = torch.tensor([[1, 2, 3]])             # you will pass
loss_fn = nn.CrossEntropyLoss()

logits = model(x)
loss = loss_fn(logits.reshape(-1, 4), y.reshape(-1))
loss.backward()
print("loss:", round(loss.item(), 4))   # 1.4202
print("grad bias_ih (i, f, g, o):", model.lstm.bias_ih_l0.grad)
# [0.0012, 0.0053, -0.0065, 0.0022, -0.0286, -0.1169, -0.0042, 0.0124], same as db in version 2

opt = torch.optim.SGD(model.parameters(), lr=0.5)
opt.step()
with torch.no_grad():
    print("loss after one step:", round(loss_fn(model(x).reshape(-1, 4), y.reshape(-1)).item(), 4))  # 1.3606
```

### The memory experiment from Part 1

<p>
  A short version of the experiment on the built-in <code>nn.RNN</code> and <code>nn.LSTM</code>. Their initial weights are set up differently from the cells in the main experiment, so individual runs may differ, but the picture is the same.
</p>

```python
import torch
from torch import nn

H, STEPS, T = 8, 3000, 50

def batch(n, gen):
    """First token A (0) or B (1), then T-1 noise tokens x (2) / y (3)."""
    first = torch.randint(0, 2, (n,), generator=gen)
    noise = torch.randint(2, 4, (n, T - 1), generator=gen)
    tokens = torch.cat([first[:, None], noise], 1)
    return nn.functional.one_hot(tokens, 4).float(), first

class Memory(nn.Module):
    def __init__(self, kind, forget_bias=1.0):
        super().__init__()
        cls = nn.LSTM if kind == "lstm" else nn.RNN
        self.rnn = cls(4, H, batch_first=True)
        if kind == "lstm":
            with torch.no_grad():
                self.rnn.bias_ih_l0[H:2 * H] = forget_bias   # block f
                self.rnn.bias_hh_l0[H:2 * H] = 0.0
        self.out = nn.Linear(H, 2)

    def forward(self, x):
        h, _ = self.rnn(x)
        return self.out(h[:, -1])         # answer only at the last time step

def train(kind, forget_bias=1.0, seed=0):
    torch.manual_seed(seed)
    gen = torch.Generator().manual_seed(1000 + seed)
    net = Memory(kind, forget_bias)
    opt = torch.optim.Adam(net.parameters(), lr=1e-2)
    for step in range(STEPS):
        x, y = batch(64, gen)
        loss = nn.functional.cross_entropy(net(x), y)
        opt.zero_grad()
        loss.backward()
        nn.utils.clip_grad_norm_(net.parameters(), 1.0)
        opt.step()
    x, y = batch(2000, torch.Generator().manual_seed(99))
    with torch.no_grad():
        return (net(x).argmax(1) == y).float().mean().item()

torch.set_num_threads(4)
print("RNN            T=50 accuracy:", train("rnn"))         # 0.4885
print("LSTM, b_f = 1  T=50 accuracy:", train("lstm", 1.0))  # 0.4785
print("LSTM, b_f = 3  T=50 accuracy:", train("lstm", 3.0))  # 1.0
```

## Part 9. GRU and other variants

<p>
  The most common relative of LSTM is GRU (gated recurrent unit, Cho et al., 2014). It has no separate memory: <span class="math-inline" data-tex="h_t"></span> itself plays the role of the line <span class="math-inline" data-tex="c"></span>, and there are two gates.
</p>

<div class="math-display" data-tex="\begin{aligned}
z_t&=\sigma\left(x_tW_{xz}+h_{t-1}W_{hz}+b_z\right)&&\text{update gate}\\
r_t&=\sigma\left(x_tW_{xr}+h_{t-1}W_{hr}+b_r\right)&&\text{reset gate}\\
\hat h_t&=\tanh\left(x_tW_{xh}+(r_t\odot h_{t-1})W_{hh}+b_h\right)&&\text{candidate}\\
h_t&=(1-z_t)\odot h_{t-1}+z_t\odot\hat h_t
\end{aligned}"></div>

<p>
  The last line repeats the idea of <span class="math-inline" data-tex="c_t = f\odot c_{t-1} + i\odot g"></span>, but the shares of forgetting and writing are tied together: <span class="math-inline" data-tex="f = 1-z"></span>, <span class="math-inline" data-tex="i = z"></span>, so the share erased is the share written. The reset gate <span class="math-inline" data-tex="r_t"></span> decides which part of the past state the candidate sees at all. In PyTorch, <span class="math-inline" data-tex="z"></span> and <span class="math-inline" data-tex="1-z"></span> swap roles in the last line; the formulas are equivalent.
</p>

<div class="lstm-table"><table class="shape-table">
  <tr><th>cell</th><th>state</th><th>layers</th><th>parameters</th><th>gradient back along the direct path</th></tr>
  <tr><td>RNN</td><td><span class="math-inline" data-tex="h"></span></td><td>1</td><td><span class="math-inline" data-tex="EH + H^2 + H"></span></td><td><span class="math-inline" data-tex="\left(\cdot\odot(1-h^2)\right)W_{hh}^{\top}"></span></td></tr>
  <tr><td>LSTM</td><td><span class="math-inline" data-tex="h"></span> and <span class="math-inline" data-tex="c"></span></td><td>4</td><td><span class="math-inline" data-tex="4(EH + H^2 + H)"></span></td><td><span class="math-inline" data-tex="\odot f_t"></span></td></tr>
  <tr><td>GRU</td><td><span class="math-inline" data-tex="h"></span></td><td>3</td><td><span class="math-inline" data-tex="3(EH + H^2 + H)"></span></td><td><span class="math-inline" data-tex="\odot(1-z_t)"></span></td></tr>
  <tr><td>LSTM with peephole</td><td><span class="math-inline" data-tex="h"></span> and <span class="math-inline" data-tex="c"></span></td><td>4</td><td><span class="math-inline" data-tex="+\,3H"></span></td><td>the gates also see <span class="math-inline" data-tex="c"></span></td></tr>
</table></div>

<p>
  In practice GRU and LSTM solve the same tasks with similar quality; GRU is a quarter lighter. Peephole connections (Gers and Schmidhuber, 2000) give the gates an elementwise input <span class="math-inline" data-tex="c_{t-1}"></span>; the standard libraries do not have them. Later recurrence was dropped entirely: <a href="article.html?slug=transformer">the transformer</a> connects any two tokens directly through attention, and the gradient does not have to go through all the time steps between them.
</p>

## Part 10. What you should be able to reproduce from memory

<ol class="end-list">
  <li><strong>An LSTM consists of an RNN cell, the memory <span class="math-inline" data-tex="c_t"></span> and three gates.</strong> The candidate <span class="math-inline" data-tex="g_t"></span> is the old RNN cell.</li>
  <li><strong>The gates are fully connected layers with a sigmoid</strong> on the same input <span class="math-inline" data-tex="[x_t, h_{t-1}]"></span>; their values from 0 to 1 work as shares.</li>
  <li><strong>Memory:</strong> <span class="math-inline" data-tex="c_t = f_t\odot c_{t-1} + i_t\odot g_t"></span>: forget part of the old, write part of the new, only elementwise.</li>
  <li><strong>Output:</strong> <span class="math-inline" data-tex="h_t = o_t\odot\tanh c_t"></span>; the output layer and the next time step see only <span class="math-inline" data-tex="h_t"></span>.</li>
  <li><strong>Two streams go back:</strong> <span class="math-inline" data-tex="dh_t"></span> through the four matrices <span class="math-inline" data-tex="W_{h\cdot}"></span>, and <span class="math-inline" data-tex="dc_t"></span> along the memory line.</li>
  <li><strong>Along the memory line</strong> <span class="math-inline" data-tex="dc_{t-1}"></span> receives <span class="math-inline" data-tex="dc_t\odot f_t"></span>: no matrix and no derivative of <span class="math-inline" data-tex="\tanh"></span>.</li>
  <li><strong>This works only if <span class="math-inline" data-tex="f\approx1"></span></strong> where the network needs to remember. The bias <span class="math-inline" data-tex="b_f"></span> has to be set to a value from 1 to 3 at initialization.</li>
  <li><strong>Shapes:</strong> <span class="math-inline" data-tex="W_x"></span> has shape <span class="math-inline" data-tex="[E\times4H]"></span>, <span class="math-inline" data-tex="W_h"></span> has shape <span class="math-inline" data-tex="[H\times4H]"></span>, and the pre-activations <span class="math-inline" data-tex="[B\times4H]"></span> are cut into four pieces <span class="math-inline" data-tex="[B\times H]"></span>.</li>
  <li><strong>Cost:</strong> four times more parameters and multiplications than in an RNN, and five times more stored values per time step.</li>
  <li><strong>In PyTorch</strong> the weights are stored transposed, the blocks go in the order i, f, g, o, and there are two biases.</li>
</ol>

<p class="tiny">
  The numbers of the forward and backward passes were computed by a NumPy script and checked by central differences (<span class="math-inline" data-tex="\varepsilon = 10^{-6}"></span>, discrepancy <span class="math-inline" data-tex="1.7\cdot10^{-10}"></span>); the values are rounded to four decimal places. The memory experiment: PyTorch, <code>nn.RNNCell</code> and <code>nn.LSTMCell</code>, <span class="math-inline" data-tex="H = 8"></span>, Adam with step 0.01, batch 64, 3000 steps (8000 for the separate <span class="math-inline" data-tex="T = 100"></span> column), five random seeds per table cell.
</p>
