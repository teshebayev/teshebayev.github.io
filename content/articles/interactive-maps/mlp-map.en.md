<p class="lead">One full training step of a fully connected network on a single canvas, with live numbers: six iris flowers go through the forward pass, the loss function, the backward pass and the weight update. There are twenty steps, and every gradient sits right below the variable it is taken with respect to.</p>

<p>The network is small so that every matrix fits on the screen: <code>4 → 8 → 5 → 3</code>, that is, four flower features, two hidden layers and three species at the output. The batch has six irises, two of each species. At the top the network is drawn as the usual circles and lines, and below it the same computation is written with matrices. All numbers are computed right in the browser.</p>

<ul>
  <li><b>Next</b> and <b>←</b> or the arrow keys (after you click the map) switch steps; the camera flies to the right part of the diagram by itself.</li>
  <li><b>Drag</b> to move the map, use <b>Ctrl + wheel</b> or a touchpad pinch to zoom; the “Return camera to step” button takes you back to the current step.</li>
  <li><b>Hover over a cell, neuron or connection</b> to see its exact value.</li>
  <li><b>Flower</b> chooses whose path to highlight, <b>activation</b> switches between ReLU, tanh and σ, and <b>η</b> sets the learning rate.</li>
  <li><b>Training step</b> and <b>×10</b> apply the weight update and show how the loss goes down; <b>new weights</b> restarts training from a different random initialization.</li>
</ul>

<demo src="content/articles/interactive-maps/demos/mlp-map.en.html" height="min(88vh, 920px)"></demo>

<p><a href="content/articles/interactive-maps/demos/mlp-map.en.html" target="_blank" rel="noopener">Open the map in full screen ↗</a>: on a wide screen the diagram and the step panel sit side by side.</p>
