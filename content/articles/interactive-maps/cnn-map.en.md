<p class="lead">One full training step of a convolutional network on a single canvas, with live numbers: six real handwritten digits of size 8 × 8 go through two convolutions, max pooling, flatten and a fully connected layer, then through the backward pass and the weight update. There are twenty steps, and every gradient sits right below the variable it is taken with respect to.</p>

<p>The network is small so that every feature map fits on the screen: an 8 × 8 input, a first convolution with two filters, a second with three filters whose kernels span the full depth, then max pooling, flatten and Dense for three classes: the digits 0, 1 and 7. The batch has six images, two of each class. All numbers are computed right in the browser.</p>

<ul>
  <li><b>Next</b> and <b>←</b> or the arrow keys (after you click the map) switch steps; the camera flies to the right part of the diagram by itself.</li>
  <li><b>Drag</b> to move the map, use <b>Ctrl + wheel</b> or a touchpad pinch to zoom; the “Return camera to step” button takes you back to the current step.</li>
  <li><b>Hover over a cell</b> to see the input window it was computed from.</li>
  <li><b>Image</b> chooses which digit to show, <b>window</b> controls the sliding window of the convolution (‹ › and pause), and <b>η</b> sets the learning rate.</li>
  <li><b>Training step</b> and <b>×10</b> apply the weight update and show how the loss goes down; <b>new weights</b> restarts training from a different random initialization.</li>
</ul>

<demo src="content/articles/interactive-maps/demos/cnn-map.en.html" height="min(88vh, 920px)"></demo>

<p><a href="content/articles/interactive-maps/demos/cnn-map.en.html" target="_blank" rel="noopener">Open the map in full screen ↗</a>: on a wide screen the diagram and the step panel sit side by side.</p>
