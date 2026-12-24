<p class="lead">A trained GPT on a single canvas. Type the beginning of a phrase and the network continues it character by character, while the map shows how each character became a vector, where each attention head looked and where the probabilities of the next character came from.</p>

<p>The model is a scaled-down GPT-2: a vocabulary of 40 characters, a window of 32 characters, vectors of 64 numbers, two blocks with four attention heads each and an MLP <code>64 → 256 → 64</code>. That is 104 704 parameters in total. The network was trained on 1.9 million characters of Pushkin’s prose and poetry in Russian. On the 10% of the text it never saw, the average loss is 1.83 nats per character. The real weights are embedded in the page, and the forward pass is computed in the browser.</p>

<p>The eighteen steps of the guide lead from a character to probabilities: the character id, the character and position embeddings, LayerNorm, Q, K and V, the scores q·k/√d, the mask, softmax, what the heads have learned, the residual connection, the MLP, the second block, logits and loss, temperature and sampling, generation.</p>

<p>The map is modeled on <a href="https://poloclub.github.io/transformer-explainer/" target="_blank" rel="noopener">Transformer Explainer</a>, which takes apart GPT-2 small in the same way: 124 million parameters, a vocabulary of 50 257 tokens. Our model is over a thousand times smaller, so every number fits on the map.</p>

<ul>
  <li><b>Next</b> and <b>Back</b> or the arrow keys switch steps; the camera flies to the right part of the map by itself. <b>Camera to step</b> brings it back, and <b>Whole map</b> shows both rows of the diagram.</li>
  <li><b>Text</b>: type your own beginning. The model was trained on Russian text, so the input has to be in Russian too. Characters that are not in the vocabulary (Latin letters, digits, quotation marks) are unknown to the network and are removed. <b>Openings</b>: ready-made lines.</li>
  <li><b>Next character</b> adds one character, <b>Keep writing</b> adds forty. <b>Temperature</b> and <b>Sampling</b> decide how a character is picked from the distribution.</li>
  <li><b>Block</b>, <b>Head</b> and <b>Matrix</b> set which block and which head to show and at which stage to show the attention matrix: scores, after the mask, or weights after softmax.</li>
  <li><b>Hover</b> over a cell to see its exact value. <b>Click</b> a row to select a position, and the arcs to the left of the characters show where it looks. Click a column heading to open its breakdown on the right.</li>
  <li><b>Drag</b> to move the map, use <b>Ctrl + wheel</b> or a touchpad pinch to zoom.</li>
</ul>

<demo src="content/articles/interactive-maps/demos/gpt-map.en.html" height="min(88vh, 920px)"></demo>

<p><a href="content/articles/interactive-maps/demos/gpt-map.en.html" target="_blank" rel="noopener">Open the map in full screen ↗</a>: on a wide screen the diagram and the step panel sit side by side.</p>

<p>Each step is covered in more detail in the articles <a href="article.html?slug=language-models-intro">Language models</a>, <a href="article.html?slug=self-attention">Self-attention</a> and <a href="article.html?slug=transformer">Transformer: from a token to the output word</a>. The encoder of the same transformer, on toy numbers, is on the <a href="article.html?slug=transformer-encoder-map">encoder map</a>.</p>
