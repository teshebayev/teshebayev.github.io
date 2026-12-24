<p class="lead">One full training step of a recurrent network on a single canvas, with live numbers: the network reads the word “severe” one letter at a time and guesses the next letter at every step, then the gradient goes back through time (BPTT) and updates the shared weights. There are eighteen steps.</p>

<p>The network is small so that every matrix fits on the screen: an Elman RNN with a vocabulary of four letters (s, e, v, r), a hidden state of six neurons and five time steps: the input is “sever”, the target is “evere”. At the top the network is unrolled in time, and below it the same computation is written with matrices, where each row corresponds to one time step. All numbers are computed right in the browser.</p>

<ul>
  <li><b>Next</b> and <b>←</b> or the arrow keys (after you click the map) switch steps; the camera flies to the right part of the diagram by itself.</li>
  <li><b>Drag</b> to move the map, use <b>Ctrl + wheel</b> or a touchpad pinch to zoom; the “Return camera to step” button takes you back to the current step.</li>
  <li><b>Hover over a cell</b> to see its time step and neuron.</li>
  <li><b>Time</b> moves through the time steps (‹ › and pause), and <b>η</b> sets the learning rate.</li>
  <li><b>Training step</b> and <b>×10</b> apply the weight update and show how the loss goes down; <b>new weights</b> restarts training from a different random initialization.</li>
</ul>

<demo src="content/articles/interactive-maps/demos/rnn-map.en.html" height="min(88vh, 920px)"></demo>

<p><a href="content/articles/interactive-maps/demos/rnn-map.en.html" target="_blank" rel="noopener">Open the map in full screen ↗</a>: on a wide screen the diagram and the step panel sit side by side.</p>
