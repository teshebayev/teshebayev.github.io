<p class="lead">An already trained fully connected network on a single canvas: you feed it a handwritten digit, your own or one from MNIST, and see which neurons it lit up, which connections carried the signal and which pixels shifted the answer.</p>

<p>The <code>784 → 16 → 16 → 10</code> network with ReLU was trained on 60 000 MNIST digits: a 28×28 image is unrolled into 784 numbers, followed by two hidden layers of 16 neurons each and 10 outputs, one per digit. There are 13 002 parameters in total, the real trained weights are embedded in the page, and the forward pass is computed right in the browser. The nine steps of the guide take you from the input to the answer: a first-layer neuron as a 28×28 template, ReLU switching off part of the network, the second layer, softmax and loss, the gradient of the output with respect to the pixels, and how the classes separate layer by layer on 1000 test digits.</p>

<ul>
  <li><b>Next</b> and <b>Back</b> or the arrow keys switch the steps of the guide.</li>
  <li><b>The strip of digits at the top</b> changes the input; the network misreads the four digits with a red corner. The <b>Draw your own</b> button lets you write a digit with a mouse or a finger and feed it to the network right away.</li>
  <li><b>Lines show</b> the contribution w·a for the current digit or the weights themselves; <b>at the input</b> you can show the pixels, the contribution of each pixel, or the gradient of the selected neuron with respect to the pixels.</li>
  <li><b>Click a neuron</b> to open its weights, its contributions and the digits that activate it most strongly on the right; <b>hover</b> over a neuron to see its exact value.</li>
  <li><b>Drag</b> to move the map, use <b>Ctrl + wheel</b> or a touchpad pinch to zoom; the “Reset zoom” button brings back the full view.</li>
</ul>

<demo src="content/articles/interactive-maps/demos/mnist-mlp-map.en.html" height="min(88vh, 920px)"></demo>

<p><a href="content/articles/interactive-maps/demos/mnist-mlp-map.en.html" target="_blank" rel="noopener">Open the map in full screen ↗</a>: on a wide screen the diagram and the step panel sit side by side.</p>
