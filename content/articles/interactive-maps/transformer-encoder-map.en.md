<p class="lead">One whole layer of a transformer encoder on a single canvas, with live numbers: the sentence “cats sleep by windows”, padded to six tokens, goes through all eighteen steps, from embeddings to the layer output.</p>

<p>The sizes are toy-like so that every matrix fits on the screen: <code>seq_len = 6</code>, <code>d_model = 8</code>, four heads with <code>d<sub>k</sub> = 2</code>, <code>d<sub>ff</sub> = 16</code>. All numbers are computed right in the browser, so you can change them and watch what happens.</p>

<ul>
  <li><b>Next</b> and <b>←</b> or the arrow keys (after you click the map) switch steps; the camera flies to the right part of the diagram by itself.</li>
  <li><b>Drag</b> to move the map, use <b>Ctrl + wheel</b> or a touchpad pinch to zoom; the “Return camera to step” button takes you back to the current step.</li>
  <li><b>Hover over a cell</b> to see its exact value and highlight the token’s row.</li>
  <li><b>Head 1–4</b>, <b>padding mask</b>, <b>divide by √d<sub>k</sub></b>, <b>new random weights</b>: these controls recompute the whole map.</li>
</ul>

<demo src="content/articles/interactive-maps/demos/transformer-encoder-map.en.html" height="min(88vh, 920px)"></demo>

<p><a href="content/articles/interactive-maps/demos/transformer-encoder-map.en.html" target="_blank" rel="noopener">Open the map in full screen ↗</a>: on a wide screen the diagram and the step panel sit side by side.</p>

<p>Each step is explained in detail in the articles <a href="article.html?slug=self-attention">Self-attention</a> and <a href="article.html?slug=transformer">Transformer: from a token to the output word</a>.</p>
