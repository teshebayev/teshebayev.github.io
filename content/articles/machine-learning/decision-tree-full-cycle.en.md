<style>
  .prose pre { width: 0; min-width: 100%; box-sizing: border-box; }
  .prose .dt-table { overflow-x: auto; width: 0; min-width: 100%; margin: 1.5em 0; }
  .prose .dt-table table { margin: 0; }
  .prose .math-display, .prose .dt-formula { width: 0; min-width: 100%; box-sizing: border-box; }
  .prose .dt-live { border: 1px solid #E0DDD3; border-radius: 16px; padding: 20px 22px; margin: 26px 0;
                    background: #FFFFFF; color: #111111; }
  .prose .dt-live-head strong { font-size: 17px; color: #111111; }
  .prose .dt-live-head p { margin: 6px 0 0; font-size: 14px; color: #5E5850; }
  .prose .dt-live-grid { display: grid; grid-template-columns: minmax(0, 1.5fr) minmax(220px, 1fr); gap: 22px;
                         margin-top: 16px; align-items: start; }
  .prose .dt-live svg { width: 100%; display: block; font-family: Helvetica, Arial, sans-serif; }
  .prose .dt-controls { display: flex; flex-direction: column; gap: 12px; }
  .prose .dt-counter { display: grid; grid-template-columns: 1fr 34px 42px 34px; align-items: center; gap: 6px;
                       font-size: 14px; color: #5E5850; }
  .prose .dt-counter output { text-align: center; font-weight: 700; font-size: 18px; color: #111111;
                              font-variant-numeric: tabular-nums; }
  .prose .dt-live button { font-family: inherit; font-size: 14px; color: #111111; background: #FFFFFF;
                           border: 1px solid #C9C3B6; border-radius: 8px; padding: 5px 9px; cursor: pointer; }
  .prose .dt-live button:hover { border-color: #3576C0; }
  .prose .dt-live button[aria-pressed="true"] { background: #3576C0; border-color: #3576C0; color: #FFFFFF; }
  .prose .dt-presets { display: flex; flex-wrap: wrap; gap: 6px; }
  .prose .dt-presets button { font-size: 13px; }
  .prose .dt-metrics { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
  .prose .dt-metric { border: 1px solid #E0DDD3; border-radius: 10px; padding: 7px 10px; }
  .prose .dt-metric span { display: block; font-size: 12px; color: #5E5850; }
  .prose .dt-metric strong { font-size: 17px; font-variant-numeric: tabular-nums; color: #111111; }
  .prose .dt-metric.is-main { grid-column: 1 / -1; border-color: #73B222; background: #F4FAEC; }
  .prose .dt-metric.is-main strong { font-size: 22px; color: #5F9420; }
  .prose .dt-control label { display: flex; justify-content: space-between; font-size: 14px; color: #5E5850; margin-bottom: 6px; }
  .prose .dt-control output { font-weight: 700; color: #111111; font-variant-numeric: tabular-nums; }
  .prose .dt-control input[type=range] { width: 100%; accent-color: #C29E08; }
  .prose .dt-seg { display: flex; gap: 6px; }
  .prose .dt-seg button { flex: 1; }
  .prose .dt-formula { margin-top: 14px; padding: 10px; border: 1px solid #E0DDD3; border-radius: 10px;
                       text-align: center; overflow-x: auto; color: #111111; font-size: 15px; }
  .prose .dt-note { font-size: 13px; color: #5E5850; margin: 10px 0 0; }
  .prose .dt-bars { margin-top: 14px; overflow-x: auto; width: 0; min-width: 100%; }
  @media (max-width: 820px) { .prose .dt-bars svg { min-width: 640px; } }
  .prose .dt-metric strong.two { white-space: pre-line; font-size: 16px; line-height: 1.35; }
  .prose .dt-bars rect.bar { cursor: pointer; }
  .prose .dt-groups { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; margin-top: 16px; }
  .prose .dt-group { border: 1px solid #E0DDD3; border-radius: 12px; padding: 10px 12px; min-width: 0; }
  .prose .dt-group .dt-formula { margin-top: 8px; font-size: 12.5px; padding: 8px 4px; }
  @media (max-width: 820px) { .prose .dt-live-grid, .prose .dt-groups { grid-template-columns: 1fr; } .prose .dt-live { padding: 16px 14px; } }
</style>

<p class="lead">
  A decision tree predicts an answer with a series of questions of the form “is this feature at most the threshold?”. Using ten students, we will work through how such a tree answers, how it chooses its questions, and why a single tree overfits easily.
</p>

<p>
  The task is the same as in the logistic regression article: given study hours and the number of absences, predict whether a student will pass the exam. Logistic regression drew one straight line across the feature plane and computed the probability from the distance to it. A tree cuts the same plane into rectangles, and in each one the answer is the majority among the training students who landed in that rectangle.
</p>

<p>
  Every number in the article can be recomputed by hand: there are ten students and two features, and the only math you need is the base-2 logarithm. The order is as follows: first a finished tree and how it answers, then entropy and information gain, which the tree uses to choose questions, then recursive building and the Gini index. After that come two weaknesses of a single tree, overfitting and instability, and finally the code, from scratch and in <code>sklearn</code>.
</p>

<div class="callout-blue">
  <strong>How to use the interactives:</strong> in the step-by-step diagrams press “Next” and look at the bright part; everything else is dimmed. Each step is explained in the text under the diagram. The ← → keys work when the diagram is in focus. In the three live blocks (entropy, the threshold search by entropy and by Gini) the numbers are recalculated on every click.
</div>

## Part 1. How a tree divides the plane

<p>
  Here is the data. Hours and absences are written as they are, without scaling: the tree compares each feature only with that feature’s own threshold, so the units of measurement do not affect the result. If we divide the hours by 10, the threshold “13 hours” becomes “1.3”, and the tree stays the same.
</p>

<div class="dt-table"><table class="shape-table">
  <tr><th>#</th><th>Study hours</th><th>Absences</th><th>Passed</th></tr>
  <tr><td>1</td><td>2</td><td>3</td><td>0</td></tr>
  <tr><td>2</td><td>4</td><td>7</td><td>0</td></tr>
  <tr><td>3</td><td>6</td><td>4</td><td>0</td></tr>
  <tr><td>4</td><td>8</td><td>1</td><td>1</td></tr>
  <tr><td>5</td><td>10</td><td>8</td><td>0</td></tr>
  <tr><td>6</td><td>12</td><td>5</td><td>0</td></tr>
  <tr><td>7</td><td>14</td><td>2</td><td>1</td></tr>
  <tr><td>8</td><td>16</td><td>6</td><td>1</td></tr>
  <tr><td>9</td><td>18</td><td>3</td><td>1</td></tr>
  <tr><td>10</td><td>20</td><td>4</td><td>1</td></tr>
</table></div>

<p>
  Five out of ten passed. Overall, the more hours, the more often students pass, but there are exceptions: student 4 studied for only 8 hours and passed, while student 6 studied for 12 hours and failed. Let us see how the tree deals with them.
</p>

<div class="stage" id="stageBuild" tabindex="0">
  <div class="stage-figure">
<svg id="dtBuild" viewBox="0 0 960 500" role="img" aria-label="Building a decision tree on ten students: two thresholds divide the plane into three rectangles"><style>#dtBuild { font-family: Helvetica, Arial, sans-serif; }</style>
<text x="70" y="30" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">students on the plane</text><text x="575" y="30" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">the resulting tree</text>
<g data-key="ax"><rect x="70" y="60" width="462" height="360" rx="0" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><line x1="70" y1="420" x2="70" y2="425" stroke="#5E5850" stroke-width="1"/><text x="70" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">0</text><line x1="154" y1="420" x2="154" y2="425" stroke="#5E5850" stroke-width="1"/><text x="154" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">4</text><line x1="238" y1="420" x2="238" y2="425" stroke="#5E5850" stroke-width="1"/><text x="238" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">8</text><line x1="322" y1="420" x2="322" y2="425" stroke="#5E5850" stroke-width="1"/><text x="322" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">12</text><line x1="406" y1="420" x2="406" y2="425" stroke="#5E5850" stroke-width="1"/><text x="406" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">16</text><line x1="490" y1="420" x2="490" y2="425" stroke="#5E5850" stroke-width="1"/><text x="490" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">20</text><line x1="65" y1="420" x2="70" y2="420" stroke="#5E5850" stroke-width="1"/><text x="61" y="425" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">0</text><line x1="65" y1="348" x2="70" y2="348" stroke="#5E5850" stroke-width="1"/><text x="61" y="353" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">2</text><line x1="65" y1="276" x2="70" y2="276" stroke="#5E5850" stroke-width="1"/><text x="61" y="281" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">4</text><line x1="65" y1="204" x2="70" y2="204" stroke="#5E5850" stroke-width="1"/><text x="61" y="209" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">6</text><line x1="65" y1="132" x2="70" y2="132" stroke="#5E5850" stroke-width="1"/><text x="61" y="137" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">8</text><line x1="65" y1="60" x2="70" y2="60" stroke="#5E5850" stroke-width="1"/><text x="61" y="65" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">10</text><text x="301" y="464" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">study hours</text><text x="36" y="240" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400" transform="rotate(-90 36 240.0)">absences</text></g>
<g data-key="reg3" data-only="1"><rect x="343" y="60" width="189" height="360" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><circle cx="516" cy="76" r="11" fill="#FFFFFF" stroke="#73B222" stroke-width="1.6"/><text x="516" y="80.5" font-size="12" fill="#73B222" text-anchor="middle" font-weight="700">3</text></g>
<g data-key="reg12" data-only="1"><rect x="70" y="348" width="273" height="72" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><circle cx="327" cy="364" r="11" fill="#FFFFFF" stroke="#73B222" stroke-width="1.6"/><text x="327" y="368.5" font-size="12" fill="#73B222" text-anchor="middle" font-weight="700">1</text><rect x="70" y="60" width="273" height="288" rx="0" fill="#FCE9E9" stroke="none" stroke-width="0"/><circle cx="327" cy="76" r="11" fill="#FFFFFF" stroke="#C30B0A" stroke-width="1.6"/><text x="327" y="80.5" font-size="12" fill="#C30B0A" text-anchor="middle" font-weight="700">2</text></g>
<g data-key="v1" data-only="1"><line x1="343" y1="60" x2="343" y2="420" stroke="#C29E08" stroke-width="2.4"/><text x="343" y="54" font-size="12" fill="#8F7406" text-anchor="middle" font-weight="700">hours = 13</text></g>
<g data-key="cnt" data-only="1"><text x="206.5" y="86" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">left 6: 1 passed, 5 failed</text><text x="437.5" y="86" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">right 4: 4 passed</text></g>
<g data-key="h2" data-only="1"><line x1="70" y1="348" x2="343" y2="348" stroke="#C29E08" stroke-width="2.4"/><text x="337" y="341" font-size="12" fill="#8F7406" text-anchor="end" font-weight="700">absences = 2</text></g>
<g data-key="pts"><circle cx="112" cy="312" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="112" y="316.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="154" cy="168" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="154" y="172.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="196" cy="276" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="196" y="280.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><circle cx="238" cy="384" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="238" y="388.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">4</text><circle cx="280" cy="132" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="280" y="136.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">5</text><circle cx="322" cy="240" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="322" y="244.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">6</text><circle cx="364" cy="348" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="364" y="352.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">7</text><circle cx="406" cy="204" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="406" y="208.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">8</text><circle cx="448" cy="312" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="448" y="316.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">9</text><circle cx="490" cy="276" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="490" y="280.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">10</text></g>
<g data-key="ring4" data-only="1"><circle cx="238" cy="384" r="17" fill="none" stroke="#C30B0A" stroke-width="2.2" stroke-dasharray="4 3"/><text x="260" y="370" font-size="12" fill="#9C0908" text-anchor="start" font-weight="700">student 4</text></g>
<g data-key="bnd" data-only="1"><path d="M 343 60 L 343 348 L 70 348" fill="none" stroke="#111111" stroke-width="3.4" stroke-linejoin="round"/><text x="351" y="120" font-size="12" fill="#111111" text-anchor="start" font-weight="700">boundary:</text><text x="351" y="138" font-size="12" fill="#111111" text-anchor="start" font-weight="400">only vertical</text><text x="351" y="156" font-size="12" fill="#111111" text-anchor="start" font-weight="400">and horizontal pieces</text></g>
<g data-key="root0" data-only="1"><rect x="650" y="64" width="220" height="62" rx="10" fill="#FFFFFF" stroke="#A8A296" stroke-width="1.6"/><text x="760" y="89" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="700">all 10 students</text><circle cx="701.5" cy="109" r="5" fill="#73B222"/><circle cx="714.5" cy="109" r="5" fill="#73B222"/><circle cx="727.5" cy="109" r="5" fill="#73B222"/><circle cx="740.5" cy="109" r="5" fill="#73B222"/><circle cx="753.5" cy="109" r="5" fill="#73B222"/><circle cx="766.5" cy="109" r="5" fill="#C30B0A"/><circle cx="779.5" cy="109" r="5" fill="#C30B0A"/><circle cx="792.5" cy="109" r="5" fill="#C30B0A"/><circle cx="805.5" cy="109" r="5" fill="#C30B0A"/><circle cx="818.5" cy="109" r="5" fill="#C30B0A"/></g>
<g data-key="root1" data-only="1"><rect x="650" y="64" width="220" height="62" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="760" y="89" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">hours ≤ 13 ?</text><circle cx="701.5" cy="109" r="5" fill="#73B222"/><circle cx="714.5" cy="109" r="5" fill="#73B222"/><circle cx="727.5" cy="109" r="5" fill="#73B222"/><circle cx="740.5" cy="109" r="5" fill="#73B222"/><circle cx="753.5" cy="109" r="5" fill="#73B222"/><circle cx="766.5" cy="109" r="5" fill="#C30B0A"/><circle cx="779.5" cy="109" r="5" fill="#C30B0A"/><circle cx="792.5" cy="109" r="5" fill="#C30B0A"/><circle cx="805.5" cy="109" r="5" fill="#C30B0A"/><circle cx="818.5" cy="109" r="5" fill="#C30B0A"/></g>
<g data-key="e1" data-only="1"><line x1="760" y1="126" x2="680" y2="204" stroke="#A8A296" stroke-width="1.6"/><text x="704" y="169" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">yes</text><line x1="760" y1="126" x2="883" y2="204" stroke="#A8A296" stroke-width="1.6"/><text x="837.5" y="169" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">no</text></g>
<g data-key="L0" data-only="1"><rect x="585" y="204" width="190" height="62" rx="10" fill="#FFFFFF" stroke="#A8A296" stroke-width="1.6"/><text x="680" y="229" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="700">6 students</text><circle cx="647.5" cy="249" r="5" fill="#73B222"/><circle cx="660.5" cy="249" r="5" fill="#C30B0A"/><circle cx="673.5" cy="249" r="5" fill="#C30B0A"/><circle cx="686.5" cy="249" r="5" fill="#C30B0A"/><circle cx="699.5" cy="249" r="5" fill="#C30B0A"/><circle cx="712.5" cy="249" r="5" fill="#C30B0A"/></g>
<g data-key="R0" data-only="1"><rect x="827" y="204" width="112" height="62" rx="10" fill="#FFFFFF" stroke="#A8A296" stroke-width="1.6"/><text x="883" y="229" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="700">4 students</text><circle cx="863.5" cy="249" r="5" fill="#73B222"/><circle cx="876.5" cy="249" r="5" fill="#73B222"/><circle cx="889.5" cy="249" r="5" fill="#73B222"/><circle cx="902.5" cy="249" r="5" fill="#73B222"/></g>
<g data-key="R1" data-only="1"><rect x="827" y="204" width="112" height="62" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="883" y="229" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">leaf 3 · passed</text><circle cx="863.5" cy="249" r="5" fill="#73B222"/><circle cx="876.5" cy="249" r="5" fill="#73B222"/><circle cx="889.5" cy="249" r="5" fill="#73B222"/><circle cx="902.5" cy="249" r="5" fill="#73B222"/></g>
<g data-key="L1" data-only="1"><rect x="585" y="204" width="190" height="62" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="680" y="229" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">absences ≤ 2 ?</text><circle cx="647.5" cy="249" r="5" fill="#73B222"/><circle cx="660.5" cy="249" r="5" fill="#C30B0A"/><circle cx="673.5" cy="249" r="5" fill="#C30B0A"/><circle cx="686.5" cy="249" r="5" fill="#C30B0A"/><circle cx="699.5" cy="249" r="5" fill="#C30B0A"/><circle cx="712.5" cy="249" r="5" fill="#C30B0A"/></g>
<g data-key="e2" data-only="1"><line x1="680" y1="266" x2="612" y2="341" stroke="#A8A296" stroke-width="1.6"/><text x="630" y="307.5" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">yes</text><line x1="680" y1="266" x2="754" y2="341" stroke="#A8A296" stroke-width="1.6"/><text x="733" y="307.5" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">no</text></g>
<g data-key="lv" data-only="1"><rect x="552" y="341" width="120" height="62" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="612" y="366" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">leaf 1 · passed</text><circle cx="612" cy="386" r="5" fill="#73B222"/><rect x="684" y="341" width="140" height="62" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="754" y="366" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">leaf 2 · failed</text><circle cx="728" cy="386" r="5" fill="#C30B0A"/><circle cx="741" cy="386" r="5" fill="#C30B0A"/><circle cx="754" cy="386" r="5" fill="#C30B0A"/><circle cx="767" cy="386" r="5" fill="#C30B0A"/><circle cx="780" cy="386" r="5" fill="#C30B0A"/></g>
<g data-key="ok" data-only="1"><rect x="645" y="432" width="230" height="34" rx="17" fill="#F4FAEC" stroke="#73B222" stroke-width="1.5"/><text x="760" y="454" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">10 of 10 correct</text></g>
<text x="40" y="490" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">green dots: passed · red: failed · yellow lines and questions: the thresholds the tree chose</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="ax pts root0" data-focus="pts">
      <div class="step-kicker">Step 1 · data on the plane</div>
      <h4>Ten students, two axes</h4>
      <p>Each student from the table is drawn as a dot: study hours run horizontally, absences vertically. The color shows how the exam ended: green ones passed, red ones did not. The number in the dot matches the row number in the table.</p>
<p>On the right is the future tree. So far it has one node, and all ten students are in it: 5 green and 5 red. If we stopped here, we would have to guess the answer for any new student.</p>
    </div>
    <div class="step-panel" data-on="ax pts root1 e1 L0 R0 v1 cnt" data-focus="v1 root1 cnt">
      <div class="step-kicker">Step 2 · the first question</div>
      <h4>Splitting the students with one threshold</h4>
      <p>The tree asks a question about one feature: “studied for at most 13 hours?”. On the plane this question is a vertical line at 13. Everyone to the left of it answers “yes”, everyone to the right answers “no”.</p>
<p>There are 6 students on the left, and only one of them passed. There are 4 on the right, and all of them passed. Part 4 explains why the threshold is exactly 13 and why the question is about hours: the tree tries every option and takes the one that makes the groups most homogeneous.</p>
    </div>
    <div class="step-panel" data-on="ax pts root1 e1 L0 R1 v1 reg3 ring4" data-focus="R1 reg3 ring4">
      <div class="step-kicker">Step 3 · the right group is done</div>
      <h4>A homogeneous group becomes a leaf</h4>
      <p>To the right of the line all four students passed. There is no need to ask them anything else: the node becomes a <strong>leaf</strong>, and its answer is “passed”. The right part of the plane is painted green: this is how the tree will answer anyone who studied for more than 13 hours.</p>
<p>The group on the left is mixed. If we answer “failed” for all of them, there will be exactly one mistake: student 4 studied for 8 hours but passed. That student has almost no absences, just one.</p>
    </div>
    <div class="step-panel" data-on="ax pts root1 e1 L1 R1 e2 lv v1 h2 reg3 reg12" data-focus="h2 L1 lv reg12">
      <div class="step-kicker">Step 4 · the second question</div>
      <h4>The left group is split by absences</h4>
      <p>The tree asks the left node its own question: “at most two absences?”. On the plane this is a horizontal line, but only in the left part: it does not touch the right part, because these students never get there.</p>
<p>Below the line there is only student 4, who passed. Above it there are five students, and none of them passed. Both groups are homogeneous, so both nodes become leaves.</p>
    </div>
    <div class="step-panel" data-on="ax pts root1 e1 L1 R1 e2 lv v1 h2 reg3 reg12 ok" data-focus="lv R1 reg3 reg12 ok">
      <div class="step-kicker">Step 5 · the finished tree</div>
      <h4>Three leaves and three rectangles</h4>
      <p>The tree has two questions and three leaves. Each leaf corresponds to the rectangle of the plane with the same number: leaf 1 is the bottom left corner, leaf 2 is the upper left part, leaf 3 is the whole right side.</p>
<p>All ten students landed in leaves of their own color, so there are no mistakes on the training data. The depth of the tree, that is, the largest number of questions on a path from the root to a leaf, is two.</p>
    </div>
    <div class="step-panel" data-on="ax pts root1 e1 L1 R1 e2 lv reg3 reg12 bnd" data-focus="bnd">
      <div class="step-kicker">Step 6 · the decision boundary</div>
      <h4>The boundary is a staircase</h4>
      <p>The black line separates the “will pass” zone from the “will fail” zone. Each question of the tree compares one feature with a threshold, so each piece of the boundary is parallel to one of the axes: the vertical piece comes from the question about hours, the horizontal one from the question about absences.</p>
<p>On the same axes, logistic regression would draw one slanted straight line <span class="math-inline" data-tex="w_1 x_1 + w_2 x_2 + b = 0"></span>. A tree cannot draw a slanted line; it approximates one with steps, and the more questions there are, the smaller the steps.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p>
  So a trained tree stores two things: questions in the internal nodes (which feature and which threshold) and answers in the leaves. The questions are chosen during training; they are the parameters of the model, like the weights <span class="math-inline" data-tex="w"></span> in regression. But they are found by trying all the options, not by gradient descent: moving a threshold within the gap between neighboring students does not change the split at all, so the derivative with respect to the threshold is zero almost everywhere and cannot suggest a direction.
</p>

## Part 2. How the tree answers for a new student

<p>
  To get a prediction, we send the new object down the tree from the root to a leaf. In each node the object answers one question and goes to the left branch (“yes”) or to the right one (“no”). The number of questions is at most the depth of the tree; ours has at most two.
</p>

<div class="stage" id="stagePredict" tabindex="0">
  <div class="stage-figure">
<svg id="dtPredict" viewBox="0 0 960 500" role="img" aria-label="A new student goes down the tree: each node compares one feature with a threshold"><style>#dtPredict { font-family: Helvetica, Arial, sans-serif; }</style>
<text x="70" y="30" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">students on the plane</text><text x="575" y="30" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">the resulting tree</text>
<g data-key="ax"><rect x="70" y="60" width="462" height="360" rx="0" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><line x1="70" y1="420" x2="70" y2="425" stroke="#5E5850" stroke-width="1"/><text x="70" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">0</text><line x1="154" y1="420" x2="154" y2="425" stroke="#5E5850" stroke-width="1"/><text x="154" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">4</text><line x1="238" y1="420" x2="238" y2="425" stroke="#5E5850" stroke-width="1"/><text x="238" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">8</text><line x1="322" y1="420" x2="322" y2="425" stroke="#5E5850" stroke-width="1"/><text x="322" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">12</text><line x1="406" y1="420" x2="406" y2="425" stroke="#5E5850" stroke-width="1"/><text x="406" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">16</text><line x1="490" y1="420" x2="490" y2="425" stroke="#5E5850" stroke-width="1"/><text x="490" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">20</text><line x1="65" y1="420" x2="70" y2="420" stroke="#5E5850" stroke-width="1"/><text x="61" y="425" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">0</text><line x1="65" y1="348" x2="70" y2="348" stroke="#5E5850" stroke-width="1"/><text x="61" y="353" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">2</text><line x1="65" y1="276" x2="70" y2="276" stroke="#5E5850" stroke-width="1"/><text x="61" y="281" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">4</text><line x1="65" y1="204" x2="70" y2="204" stroke="#5E5850" stroke-width="1"/><text x="61" y="209" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">6</text><line x1="65" y1="132" x2="70" y2="132" stroke="#5E5850" stroke-width="1"/><text x="61" y="137" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">8</text><line x1="65" y1="60" x2="70" y2="60" stroke="#5E5850" stroke-width="1"/><text x="61" y="65" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">10</text><text x="301" y="464" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">study hours</text><text x="36" y="240" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400" transform="rotate(-90 36 240.0)">absences</text></g>
<g data-key="map"><rect x="343" y="60" width="189" height="360" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><circle cx="516" cy="76" r="11" fill="#FFFFFF" stroke="#73B222" stroke-width="1.6"/><text x="516" y="80.5" font-size="12" fill="#73B222" text-anchor="middle" font-weight="700">3</text><rect x="70" y="348" width="273" height="72" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><circle cx="327" cy="364" r="11" fill="#FFFFFF" stroke="#73B222" stroke-width="1.6"/><text x="327" y="368.5" font-size="12" fill="#73B222" text-anchor="middle" font-weight="700">1</text><rect x="70" y="60" width="273" height="288" rx="0" fill="#FCE9E9" stroke="none" stroke-width="0"/><circle cx="327" cy="76" r="11" fill="#FFFFFF" stroke="#C30B0A" stroke-width="1.6"/><text x="327" y="80.5" font-size="12" fill="#C30B0A" text-anchor="middle" font-weight="700">2</text><line x1="343" y1="60" x2="343" y2="420" stroke="#C29E08" stroke-width="2"/><line x1="70" y1="348" x2="343" y2="348" stroke="#C29E08" stroke-width="2"/></g>
<g data-key="pts"><circle cx="112" cy="312" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="112" y="316.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="154" cy="168" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="154" y="172.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="196" cy="276" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="196" y="280.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><circle cx="238" cy="384" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="238" y="388.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">4</text><circle cx="280" cy="132" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="280" y="136.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">5</text><circle cx="322" cy="240" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="322" y="244.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">6</text><circle cx="364" cy="348" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="364" y="352.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">7</text><circle cx="406" cy="204" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="406" y="208.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">8</text><circle cx="448" cy="312" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="448" y="316.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">9</text><circle cx="490" cy="276" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="490" y="280.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">10</text></g>
<g data-key="tree"><line x1="760" y1="126" x2="680" y2="204" stroke="#A8A296" stroke-width="1.6"/><text x="704" y="169" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">yes</text><line x1="760" y1="126" x2="883" y2="204" stroke="#A8A296" stroke-width="1.6"/><text x="837.5" y="169" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">no</text><line x1="680" y1="266" x2="612" y2="341" stroke="#A8A296" stroke-width="1.6"/><text x="630" y="307.5" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">yes</text><line x1="680" y1="266" x2="754" y2="341" stroke="#A8A296" stroke-width="1.6"/><text x="733" y="307.5" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">no</text><rect x="650" y="64" width="220" height="62" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="760" y="89" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">hours ≤ 13 ?</text><circle cx="701.5" cy="109" r="5" fill="#73B222"/><circle cx="714.5" cy="109" r="5" fill="#73B222"/><circle cx="727.5" cy="109" r="5" fill="#73B222"/><circle cx="740.5" cy="109" r="5" fill="#73B222"/><circle cx="753.5" cy="109" r="5" fill="#73B222"/><circle cx="766.5" cy="109" r="5" fill="#C30B0A"/><circle cx="779.5" cy="109" r="5" fill="#C30B0A"/><circle cx="792.5" cy="109" r="5" fill="#C30B0A"/><circle cx="805.5" cy="109" r="5" fill="#C30B0A"/><circle cx="818.5" cy="109" r="5" fill="#C30B0A"/><rect x="585" y="204" width="190" height="62" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="680" y="229" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">absences ≤ 2 ?</text><circle cx="647.5" cy="249" r="5" fill="#73B222"/><circle cx="660.5" cy="249" r="5" fill="#C30B0A"/><circle cx="673.5" cy="249" r="5" fill="#C30B0A"/><circle cx="686.5" cy="249" r="5" fill="#C30B0A"/><circle cx="699.5" cy="249" r="5" fill="#C30B0A"/><circle cx="712.5" cy="249" r="5" fill="#C30B0A"/><rect x="827" y="204" width="112" height="62" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="883" y="229" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">leaf 3 · passed</text><circle cx="863.5" cy="249" r="5" fill="#73B222"/><circle cx="876.5" cy="249" r="5" fill="#73B222"/><circle cx="889.5" cy="249" r="5" fill="#73B222"/><circle cx="902.5" cy="249" r="5" fill="#73B222"/><rect x="552" y="341" width="120" height="62" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="612" y="366" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">leaf 1 · passed</text><circle cx="612" cy="386" r="5" fill="#73B222"/><rect x="684" y="341" width="140" height="62" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="754" y="366" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">leaf 2 · failed</text><circle cx="728" cy="386" r="5" fill="#C30B0A"/><circle cx="741" cy="386" r="5" fill="#C30B0A"/><circle cx="754" cy="386" r="5" fill="#C30B0A"/><circle cx="767" cy="386" r="5" fill="#C30B0A"/><circle cx="780" cy="386" r="5" fill="#C30B0A"/></g>
<g data-key="a1" data-only="1"><line x1="301" y1="60" x2="301" y2="420" stroke="#3576C0" stroke-width="1.6" stroke-dasharray="5 4"/><rect x="645" y="59" width="230" height="72" rx="13" fill="none" stroke="#3576C0" stroke-width="2.4"/><line x1="760" y1="126" x2="680" y2="204" stroke="#3576C0" stroke-width="4.2" stroke-linecap="round"/><text x="575" y="448" font-size="14" fill="#2A5E9B" text-anchor="start" font-weight="700">A: hours 11 ≤ 13 → yes, go left</text></g>
<g data-key="a2" data-only="1"><line x1="70" y1="384" x2="343" y2="384" stroke="#3576C0" stroke-width="1.6" stroke-dasharray="5 4"/><rect x="580" y="199" width="200" height="72" rx="13" fill="none" stroke="#3576C0" stroke-width="2.4"/><line x1="680" y1="266" x2="612" y2="341" stroke="#3576C0" stroke-width="4.2" stroke-linecap="round"/><rect x="547" y="336" width="130" height="72" rx="13" fill="none" stroke="#3576C0" stroke-width="2.4"/><rect x="70" y="348" width="273" height="72" rx="0" fill="none" stroke="#3576C0" stroke-width="2.6"/><text x="575" y="470" font-size="14" fill="#2A5E9B" text-anchor="start" font-weight="700">absences 1 ≤ 2 → yes → leaf 1: will pass</text></g>
<g data-key="b1" data-only="1"><line x1="385" y1="60" x2="385" y2="420" stroke="#3576C0" stroke-width="1.6" stroke-dasharray="5 4"/><rect x="645" y="59" width="230" height="72" rx="13" fill="none" stroke="#3576C0" stroke-width="2.4"/><line x1="760" y1="126" x2="883" y2="204" stroke="#3576C0" stroke-width="4.2" stroke-linecap="round"/><rect x="822" y="199" width="122" height="72" rx="13" fill="none" stroke="#3576C0" stroke-width="2.4"/><rect x="343" y="60" width="189" height="360" rx="0" fill="none" stroke="#3576C0" stroke-width="2.6"/><text x="575" y="448" font-size="14" fill="#2A5E9B" text-anchor="start" font-weight="700">B: hours 15 > 13 → no → leaf 3: will pass</text><text x="575" y="470" font-size="14" fill="#5E5850" text-anchor="start" font-weight="400">the tree never asked about absences (7)</text></g>
<g data-key="A" data-only="1"><circle cx="301" cy="384" r="12.5" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.8"/><text x="301" y="389" font-size="13" fill="#3576C0" text-anchor="middle" font-weight="700">A</text></g>
<g data-key="B" data-only="1"><circle cx="385" cy="168" r="12.5" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.8"/><text x="385" y="173" font-size="13" fill="#3576C0" text-anchor="middle" font-weight="700">B</text></g>
<g data-key="lf" data-only="1"><rect x="550" y="408" width="124" height="28" rx="14" fill="#FFFFFF" stroke="#73B222" stroke-width="1.4"/><text x="612" y="427" font-size="13" fill="#5F9420" text-anchor="middle" font-weight="700">1 of 1 passed</text><rect x="698" y="408" width="124" height="28" rx="14" fill="#FFFFFF" stroke="#C30B0A" stroke-width="1.4"/><text x="760" y="427" font-size="13" fill="#9C0908" text-anchor="middle" font-weight="700">0 of 5 passed</text><rect x="821" y="303" width="124" height="28" rx="14" fill="#FFFFFF" stroke="#73B222" stroke-width="1.4"/><text x="883" y="322" font-size="13" fill="#5F9420" text-anchor="middle" font-weight="700">4 of 4 passed</text></g>
<text x="40" y="490" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">blue circles: new students who were not in the data · blue lines: their path through the tree</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="ax map pts tree A" data-focus="A">
      <div class="step-kicker">Step 1 · a new student</div>
      <h4>Student A: 11 hours, 1 absence</h4>
      <p>The tree is built, and now we can use it. Suppose student A comes along, who was not in the data: 11 hours of study and one missed class. We need to predict whether this student will pass.</p>
<p>On the plane the answer is visible right away: the blue circle is inside the green rectangle. But the model does not see the picture, it only has the tree. Let us go through it the way a program does.</p>
    </div>
    <div class="step-panel" data-on="ax map pts tree A a1" data-focus="a1">
      <div class="step-kicker">Step 2 · the root question</div>
      <h4>The root asks about hours</h4>
      <p>The root compares the student’s hours with the threshold: <span class="math-inline" data-tex="11 \le 13"></span>, the answer is “yes”, so we take the left branch. On the plane this means the point is to the left of the yellow vertical line.</p>
<p>The root does not look at absences at all. Each node asks exactly one question about one feature.</p>
    </div>
    <div class="step-panel" data-on="ax map pts tree A a1 a2" data-focus="a2">
      <div class="step-kicker">Step 3 · the question of the second node</div>
      <h4>The second question leads to a leaf</h4>
      <p>The left node compares absences: <span class="math-inline" data-tex="1 \le 2"></span>, “yes” again, and we are in leaf 1. There are no more questions, and the leaf gives its answer: “will pass”.</p>
<p>On the plane, the path through the tree narrows the region step by step: first the whole left part, then only its bottom strip. Leaf 1 is that strip.</p>
    </div>
    <div class="step-panel" data-on="ax map pts tree A B b1" data-focus="b1 B">
      <div class="step-kicker">Step 4 · the second student</div>
      <h4>One question is enough for student B</h4>
      <p>Student B studied for 15 hours and missed 7 classes. The root: <span class="math-inline" data-tex="15 > 13"></span>, the answer is “no”, the right branch, and that is already leaf 3 with the answer “will pass”.</p>
<p>Seven absences, more than any student in the table who passed, had no effect on the answer: in the right branch the tree does not ask about absences. This happened because all four of our students with more than 13 study hours passed, and there was no need to split them further.</p>
    </div>
    <div class="step-panel" data-on="ax map pts tree A B lf" data-focus="lf">
      <div class="step-kicker">Step 5 · what a leaf stores</div>
      <h4>A leaf remembers who landed in it during training</h4>
      <p>Each leaf records how many training students landed in it and how many of them passed. The leaf answers with the majority. The share of those who passed serves as an estimate of the probability:</p>
<div class="math-display" data-tex="\hat p = \frac{\text{passed in the leaf}}{\text{total in the leaf}}"></div>
<p>For leaf 3 this is <span class="math-inline" data-tex="4/4 = 1"></span>, and for leaf 1 it is also <span class="math-inline" data-tex="1/1 = 1"></span>. But leaf 1 rests on one student, and leaf 3 on four. The tree is equally confident in both answers, although they are backed by different amounts of data. We will return to this in part 7, on overfitting.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<div class="callout-blue">
  <strong>What a prediction needs:</strong> only comparisons of numbers, with no multiplications and no activation functions. This makes a tree easy to read: the path to leaf 1 is written as the rule “if hours are at most 13 and absences are at most 2, the student will pass”.
</div>

## Part 3. How homogeneous a node is: entropy

<p>
  To choose questions, we need a measure of how mixed the classes in a node are. It has to meet three requirements. If all students in the node belong to one class, the measure is zero. It reaches its largest value when the classes are equally represented. And the closer the class shares are to each other, the larger it is.
</p>

<p>
  Information theory has such a measure, the Shannon entropy. An outcome with probability <span class="math-inline" data-tex="q"></span> carries <span class="math-inline" data-tex="-\log_2 q"></span> bits of information: heads in a coin toss (probability 1/2) gives 1 bit, an event with probability 1/4 gives 2 bits, and an outcome with probability 1 gives nothing, since it was known in advance. The entropy of a node is the average number of bits we get when we learn the outcome of a random student from that node:
</p>

<div class="math-display" data-tex="H = -\sum_k p_k \log_2 p_k = -p\log_2 p - (1-p)\log_2(1-p)"></div>

<p>
  Here <span class="math-inline" data-tex="p_k"></span> is the share of class <span class="math-inline" data-tex="k"></span> in the node; we have two classes, so the version on the right uses a single share, the share of those who passed, <span class="math-inline" data-tex="p"></span>. The minus sign is there because the logarithm of a share is negative, and it is convenient to have a positive entropy.
</p>

<div class="dt-live" id="entLive">
  <div class="dt-live-head"><strong>Interactive: the entropy of one node</strong>
    <p>Add and remove students and watch the point on the curve. The buttons below set the composition of our nodes.</p></div>
  <div class="dt-live-grid">
    <div><svg id="entSvg" viewBox="0 0 560 330" role="img" aria-label="Students in the node and the entropy curve"></svg></div>
    <div class="dt-controls">
      <div class="dt-counter"><span>passed</span><button type="button" data-d="p-">−</button><output id="entP">5</output><button type="button" data-d="p+">+</button></div>
      <div class="dt-counter"><span>failed</span><button type="button" data-d="f-">−</button><output id="entF">5</output><button type="button" data-d="f+">+</button></div>
      <div class="dt-presets">
        <button type="button" data-preset="5,5">root: 5 and 5</button>
        <button type="button" data-preset="1,5">left node: 1 and 5</button>
        <button type="button" data-preset="4,0">leaf: 4 and 0</button>
        <button type="button" data-preset="1,9">1 and 9</button>
      </div>
      <div class="dt-metrics">
        <div class="dt-metric"><span>share passed p</span><strong id="entShare">—</strong></div>
        <div class="dt-metric"><span>entropy H</span><strong id="entH">—</strong></div>
      </div>
    </div>
  </div>
  <div class="dt-formula" id="entFormula"></div>
</div>
<script>
(function () {
  var svg = document.getElementById('entSvg');
  if (!svg) return;
  function el(n, a, t) {
    var e = document.createElementNS('http://www.w3.org/2000/svg', n);
    for (var k in a) e.setAttribute(k, a[k]);
    if (t !== undefined) e.textContent = t;
    return e;
  }
  function fmt(v, d) { return v.toFixed(d).replace('.', '.'); }
  function H(k, n) {
    if (n === 0) return 0;
    var p = k / n, s = 0;
    [p, 1 - p].forEach(function (q) { if (q > 0) s -= q * Math.log2(q); });
    return s;
  }
  function tex(node, src, plain) {
    if (window.katex) window.katex.render(src, node, {throwOnError: false, displayMode: false});
    else node.textContent = plain;
  }
  var st = {p: 5, f: 5};
  var C = {l: 60, r: 540, t: 140, b: 296};
  function cx(p) { return C.l + p * (C.r - C.l); }
  function cy(v) { return C.b - v * (C.b - C.t); }
  function draw() {
    while (svg.firstChild) svg.removeChild(svg.firstChild);
    svg.appendChild(el('rect', {x: 0, y: 0, width: 560, height: 330, fill: '#FFFFFF'}));
    svg.appendChild(el('rect', {x: 20, y: 14, width: 520, height: 78, rx: 12, fill: '#FAFAF7', stroke: '#D8D4C8'}));
    var n = st.p + st.f, step = Math.min(26, 480 / Math.max(n, 1));
    var x0 = 280 - (n - 1) * step / 2;
    for (var i = 0; i < n; i++) {
      svg.appendChild(el('circle', {cx: x0 + i * step, cy: 53, r: Math.min(10, step / 2 - 1), fill: i < st.p ? '#73B222' : '#C30B0A',
                                    stroke: '#FFFFFF', 'stroke-width': 1.5}));
    }
    if (n === 0) svg.appendChild(el('text', {x: 280, y: 58, 'text-anchor': 'middle', 'font-size': 14, fill: '#5E5850'}, 'the node is empty'));
    svg.appendChild(el('rect', {x: C.l, y: C.t, width: C.r - C.l, height: C.b - C.t, fill: '#FFFFFF', stroke: '#D8D4C8'}));
    [0, 0.25, 0.5, 0.75, 1].forEach(function (v) {
      svg.appendChild(el('text', {x: cx(v), y: C.b + 18, 'text-anchor': 'middle', 'font-size': 12, fill: '#5E5850'}, fmt(v, 2).replace(/[,.]?0+$/, '') || '0'));
    });
    [0, 0.5, 1].forEach(function (v) {
      svg.appendChild(el('text', {x: C.l - 8, y: cy(v) + 4, 'text-anchor': 'end', 'font-size': 12, fill: '#5E5850'}, v === 0.5 ? '0.5' : String(v)));
    });
    svg.appendChild(el('text', {x: C.r, y: C.b + 32, 'text-anchor': 'end', 'font-size': 12, fill: '#5E5850'}, 'share passed p'));
    svg.appendChild(el('text', {x: C.l, y: C.t - 10, 'font-size': 12, fill: '#5E5850'}, 'entropy H'));
    var d = [];
    for (var t = 0; t <= 200; t++) d.push((t ? 'L' : 'M') + cx(t / 200) + ' ' + cy(H(t, 200)));
    svg.appendChild(el('path', {d: d.join(' '), fill: 'none', stroke: '#3576C0', 'stroke-width': 3}));
    if (n > 0) {
      var p = st.p / n, h = H(st.p, n);
      svg.appendChild(el('line', {x1: cx(p), y1: C.b, x2: cx(p), y2: cy(h), stroke: '#2A5E9B', 'stroke-dasharray': '4 3'}));
      svg.appendChild(el('circle', {cx: cx(p), cy: cy(h), r: 7, fill: '#2A5E9B', stroke: '#FFFFFF', 'stroke-width': 2}));
      var right = cx(p) > 420;
      svg.appendChild(el('text', {x: cx(p) + (right ? -12 : 12), y: cy(h) - 10, 'text-anchor': right ? 'end' : 'start',
                                  'font-size': 14, 'font-weight': 700, fill: '#2A5E9B'}, 'H = ' + fmt(h, 3)));
    }
  }
  function frac(k, n) { return '\\tfrac{' + k + '}{' + n + '}'; }
  function update() {
    var n = st.p + st.f;
    document.getElementById('entP').textContent = st.p;
    document.getElementById('entF').textContent = st.f;
    document.getElementById('entShare').textContent = n ? st.p + '/' + n + ' = ' + fmt(st.p / n, 3) : '—';
    document.getElementById('entH').textContent = n ? fmt(H(st.p, n), 3) : '—';
    var node = document.getElementById('entFormula');
    if (!n) { node.textContent = 'Entropy is not defined for an empty node.'; draw(); return; }
    var terms = [];
    if (st.p > 0) terms.push(frac(st.p, n) + '\\log_2' + frac(st.p, n));
    if (st.f > 0) terms.push(frac(st.f, n) + '\\log_2' + frac(st.f, n));
    var src = 'H = -\\left(' + terms.join(' + ') + '\\right) = ' + fmt(H(st.p, n), 3).replace(',', '.');
    tex(node, src, 'H = ' + fmt(H(st.p, n), 3));
    draw();
  }
  document.querySelectorAll('#entLive [data-d]').forEach(function (b) {
    b.addEventListener('click', function () {
      var k = b.getAttribute('data-d'), key = k[0], dv = k[1] === '+' ? 1 : -1;
      st[key] = Math.max(0, Math.min(12, st[key] + dv));
      update();
    });
  });
  document.querySelectorAll('#entLive [data-preset]').forEach(function (b) {
    b.addEventListener('click', function () {
      var v = b.getAttribute('data-preset').split(',');
      st.p = +v[0]; st.f = +v[1];
      update();
    });
  });
  update();
})();
</script>

<p>
  Values for the nodes of our tree:
</p>

<div class="dt-table"><table class="shape-table">
  <tr><th>Node</th><th>Passed</th><th>Share p</th><th>Entropy H</th></tr>
  <tr><td>root</td><td>5 of 10</td><td>1/2</td><td>1</td></tr>
  <tr><td>left node after “hours ≤ 13”</td><td>1 of 6</td><td>1/6</td><td>0.650</td></tr>
  <tr><td>any leaf</td><td>all or none</td><td>1 or 0</td><td>0</td></tr>
  <tr><td>for comparison</td><td>1 of 10</td><td>1/10</td><td>0.469</td></tr>
</table></div>

<div class="callout-blue">
  <strong>Why a pure node gives zero:</strong> one term is <span class="math-inline" data-tex="1 \cdot \log_2 1 = 0"></span>, and the other has the form <span class="math-inline" data-tex="0 \cdot \log_2 0"></span>. The logarithm of zero does not exist, but the product <span class="math-inline" data-tex="q\log_2 q"></span> tends to zero as <span class="math-inline" data-tex="q \to 0"></span>, so this term is taken to be zero. In the code this is the condition <code>if q > 0</code>.
</div>

## Part 4. How to choose a question: information gain

<p>
  A question divides a node into two groups. If the classes in the groups are less mixed than in the parent, the question is useful. Information gain shows how useful it is: the entropy of the parent minus the average entropy of the children, weighted by their size.
</p>

<div class="math-display" data-tex="IG = H(\text{parent}) - \frac{n_L}{n}H_L - \frac{n_R}{n}H_R"></div>

<p>
  Let us compute it for the question the tree chose at the root.
</p>

<div class="stage" id="stageGain" tabindex="0">
  <div class="stage-figure">
<svg id="dtGain" viewBox="0 0 960 500" role="img" aria-label="Information gain for the threshold hours at most 13, computed step by step"><style>#dtGain { font-family: Helvetica, Arial, sans-serif; }</style>
<text x="70" y="30" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">students on the plane</text>
<text x="565" y="30" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">computing information gain</text>
<g data-key="ax"><rect x="70" y="60" width="462" height="360" rx="0" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><line x1="70" y1="420" x2="70" y2="425" stroke="#5E5850" stroke-width="1"/><text x="70" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">0</text><line x1="154" y1="420" x2="154" y2="425" stroke="#5E5850" stroke-width="1"/><text x="154" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">4</text><line x1="238" y1="420" x2="238" y2="425" stroke="#5E5850" stroke-width="1"/><text x="238" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">8</text><line x1="322" y1="420" x2="322" y2="425" stroke="#5E5850" stroke-width="1"/><text x="322" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">12</text><line x1="406" y1="420" x2="406" y2="425" stroke="#5E5850" stroke-width="1"/><text x="406" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">16</text><line x1="490" y1="420" x2="490" y2="425" stroke="#5E5850" stroke-width="1"/><text x="490" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">20</text><line x1="65" y1="420" x2="70" y2="420" stroke="#5E5850" stroke-width="1"/><text x="61" y="425" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">0</text><line x1="65" y1="348" x2="70" y2="348" stroke="#5E5850" stroke-width="1"/><text x="61" y="353" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">2</text><line x1="65" y1="276" x2="70" y2="276" stroke="#5E5850" stroke-width="1"/><text x="61" y="281" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">4</text><line x1="65" y1="204" x2="70" y2="204" stroke="#5E5850" stroke-width="1"/><text x="61" y="209" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">6</text><line x1="65" y1="132" x2="70" y2="132" stroke="#5E5850" stroke-width="1"/><text x="61" y="137" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">8</text><line x1="65" y1="60" x2="70" y2="60" stroke="#5E5850" stroke-width="1"/><text x="61" y="65" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">10</text><text x="301" y="464" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">study hours</text><text x="36" y="240" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400" transform="rotate(-90 36 240.0)">absences</text></g>
<g data-key="v13" data-only="1"><rect x="343" y="60" width="189" height="360" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><line x1="343" y1="60" x2="343" y2="420" stroke="#C29E08" stroke-width="2.4"/><text x="347" y="54" font-size="12" fill="#8F7406" text-anchor="start" font-weight="700">hours = 13</text></g>
<g data-key="c13" data-only="1"><text x="206.5" y="86" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">left 6: 1 passed</text><text x="437.5" y="86" font-size="13" fill="#111111" text-anchor="middle" font-weight="400">right 4: 4 passed</text></g>
<g data-key="v11" data-only="1"><line x1="301" y1="60" x2="301" y2="420" stroke="#C29E08" stroke-width="2.4" stroke-dasharray="6 4"/><text x="297" y="54" font-size="12" fill="#8F7406" text-anchor="end" font-weight="700">hours = 11</text></g>
<g data-key="pts"><circle cx="112" cy="312" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="112" y="316.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="154" cy="168" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="154" y="172.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="196" cy="276" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="196" y="280.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><circle cx="238" cy="384" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="238" y="388.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">4</text><circle cx="280" cy="132" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="280" y="136.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">5</text><circle cx="322" cy="240" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="322" y="244.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">6</text><circle cx="364" cy="348" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="364" y="352.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">7</text><circle cx="406" cy="204" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="406" y="208.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">8</text><circle cx="448" cy="312" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="448" y="316.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">9</text><circle cx="490" cy="276" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="490" y="280.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">10</text></g>
<g data-key="r1" data-only="1"><text x="572" y="72" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">parent: 10 students, 5 passed</text><foreignObject x="565" y="81" width="370" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="H = -\left(\tfrac{5}{10}\log_2\tfrac{5}{10} + \tfrac{5}{10}\log_2\tfrac{5}{10}\right) = 1"></div></foreignObject></g>
<g data-key="r2" data-only="1"><text x="572" y="142" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">left group: 6 students, 1 passed</text><foreignObject x="565" y="151" width="370" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="H_L = -\left(\tfrac{1}{6}\log_2\tfrac{1}{6} + \tfrac{5}{6}\log_2\tfrac{5}{6}\right) = 0.650"></div></foreignObject></g>
<g data-key="r3" data-only="1"><text x="572" y="212" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">right group: 4 students, 4 passed</text><foreignObject x="565" y="221" width="370" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="H_R = -\tfrac{4}{4}\log_2\tfrac{4}{4} = 0"></div></foreignObject></g>
<g data-key="r4" data-only="1"><text x="572" y="282" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">weighting by group size</text><foreignObject x="565" y="291" width="370" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="\tfrac{6}{10}\cdot 0.650 + \tfrac{4}{10}\cdot 0 = 0.390"></div></foreignObject></g>
<g data-key="r5" data-only="1"><rect x="560" y="338" width="380" height="74" rx="12" fill="#F4FAEC" stroke="#73B222" stroke-width="1.5"/><text x="572" y="360" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">information gain</text><foreignObject x="565" y="369" width="370" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#5F9420;font-weight:400" data-tex="IG = 1 - 0.390 = 0.610"></div></foreignObject></g>
<g data-key="r6" data-only="1"><rect x="560" y="426" width="380" height="74" rx="12" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.5"/><text x="572" y="448" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">“hours ≤ 11”: 1 of 5 passed left, 4 of 5 right</text><foreignObject x="565" y="457" width="370" height="34"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#111111;font-weight:400" data-tex="H_L = H_R = 0.722,\quad IG = 1 - 0.722 = 0.278"></div></foreignObject></g>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="ax pts r1" data-focus="r1">
      <div class="step-kicker">Step 1 · entropy of the parent</div>
      <h4>Before the split, uncertainty is at its maximum</h4>
      <p>The root has 10 students, and exactly half of them passed. The shares are equal, so the entropy is one: the largest value for two classes.</p>
<p>This is the quantity we will reduce. A good question divides the students into groups that each have lower entropy.</p>
    </div>
    <div class="step-panel" data-on="ax pts r1 v13 c13 r2 r3" data-focus="v13 c13 r2 r3">
      <div class="step-kicker">Step 2 · entropy of the children</div>
      <h4>Computing the entropy of each group separately</h4>
      <p>The threshold “hours ≤ 13” divides the students into two groups. The left one has six students, and one passed: the share is <span class="math-inline" data-tex="1/6"></span>, the entropy is 0.650. In the right one all four passed: the share is one, the entropy is zero.</p>
<p>The term <span class="math-inline" data-tex="0 \cdot \log_2 0"></span> in the formula is taken to be zero: as <span class="math-inline" data-tex="q \to 0"></span>, the product <span class="math-inline" data-tex="q\log_2 q"></span> tends to zero. So for a pure group only one term remains, <span class="math-inline" data-tex="1 \cdot \log_2 1 = 0"></span>.</p>
    </div>
    <div class="step-panel" data-on="ax pts r1 v13 c13 r2 r3 r4" data-focus="r4">
      <div class="step-kicker">Step 3 · weighted average</div>
      <h4>The larger group weighs more</h4>
      <p>We add the entropies of the two groups with weights equal to their shares of students: the left group has 6 of 10, the right one 4 of 10.</p>
<div class="math-display" data-tex="H_{\text{children}} = \frac{n_L}{n}H_L + \frac{n_R}{n}H_R = 0.6 \cdot 0.650 + 0.4 \cdot 0 = 0.390"></div>
<p>Without the weights, a threshold that cuts off one student into a pure group would look good: one of the two entropies is zero. With the weights such a group contributes almost nothing, because its weight is 1/10.</p>
    </div>
    <div class="step-panel" data-on="ax pts r1 v13 c13 r2 r3 r4 r5" data-focus="r5">
      <div class="step-kicker">Step 4 · the gain</div>
      <h4>Information gain: how much the entropy dropped</h4>
      <p>Information gain equals the entropy of the parent minus the weighted entropy of the children:</p>
<div class="math-display" data-tex="IG = H - \frac{n_L}{n}H_L - \frac{n_R}{n}H_R = 1 - 0.390 = 0.610"></div>
<p>The question “hours ≤ 13” removed 61% of the uncertainty at the root. This is the score of the threshold: the larger the gain, the better the question.</p>
    </div>
    <div class="step-panel" data-on="ax pts r1 v13 r2 r3 r4 r5 v11 r6" data-focus="v11 r6">
      <div class="step-kicker">Step 5 · another threshold</div>
      <h4>The threshold “hours ≤ 11” gives less</h4>
      <p>Let us move the threshold one student to the left: student 6 (12 hours, failed) goes to the right group. Now each group has five students, and each contains one student of the other class: <span class="math-inline" data-tex="H_L = H_R = 0.722"></span>.</p>
<p>The weighted entropy is 0.722 and the gain is 0.278, less than half of the 0.610 for threshold 13. The tree compares all possible thresholds this way and takes the one with the largest gain.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p>
  It remains to decide which thresholds to try. Between the students with 12 and 14 hours, any threshold, whether 12.1 or 13.9, divides the students in the same way. So one threshold per gap between neighboring distinct values is enough; the usual choice is the midpoint, and <code>sklearn</code> does the same. There are 10 distinct values of hours and 9 gaps. Absences have 8 distinct values (three and four occur twice) and 7 gaps. That makes 16 candidates in total.
</p>

<div class="dt-live" id="splitLive">
  <div class="dt-live-head"><strong>Interactive: searching all thresholds at the root</strong>
    <p>Choose a feature and move the threshold. The bars at the bottom show the gain for all 16 candidates; you can click a bar.</p></div>
  <div class="dt-live-grid">
    <div><svg id="splitSvg" viewBox="0 0 520 450" role="img" aria-label="Students on the plane and the current threshold"></svg></div>
    <div class="dt-controls">
      <div class="dt-seg"><button type="button" data-f="0" aria-pressed="true">hours</button><button type="button" data-f="1" aria-pressed="false">absences</button></div>
      <div class="dt-control"><label for="splitR"><span>threshold</span><output id="splitT">—</output></label>
        <input id="splitR" type="range" min="0" max="8" step="1" value="5"></div>
      <div class="dt-metrics">
        <div class="dt-metric"><span id="splitLcap">left group</span><strong class="two" id="splitL">—</strong></div>
        <div class="dt-metric"><span id="splitRcap">right group</span><strong class="two" id="splitRt">—</strong></div>
        <div class="dt-metric"><span>weighted H of children</span><strong id="splitW">—</strong></div>
        <div class="dt-metric"><span>entropy of the root</span><strong>1.000</strong></div>
        <div class="dt-metric is-main"><span>information gain IG</span><strong id="splitG">—</strong></div>
      </div>
    </div>
  </div>
  <div class="dt-bars"><svg id="splitBars" viewBox="0 0 900 200" role="img" aria-label="Information gain for all 16 thresholds"></svg></div>
  <div class="dt-formula" id="splitFormula"></div>
</div>
<script>
(function () {
  var svg = document.getElementById('splitSvg');
  if (!svg) return;
  function el(n, a, t) {
    var e = document.createElementNS('http://www.w3.org/2000/svg', n);
    for (var k in a) e.setAttribute(k, a[k]);
    if (t !== undefined) e.textContent = t;
    return e;
  }
  function fmt(v, d) { return v.toFixed(d).replace('.', '.'); }
  function H(k, n) {
    if (n === 0) return 0;
    var p = k / n, s = 0;
    [p, 1 - p].forEach(function (q) { if (q > 0) s -= q * Math.log2(q); });
    return s;
  }
  function tex(node, src, plain) {
    if (window.katex) window.katex.render(src, node, {throwOnError: false, displayMode: false});
    else node.textContent = plain;
  }
  var D = [[2, 3, 0], [4, 7, 0], [6, 4, 0], [8, 1, 1], [10, 8, 0], [12, 5, 0], [14, 2, 1], [16, 6, 1], [18, 3, 1], [20, 4, 1]];
  var NAMES = ['hours', 'absences'];
  var cands = [];
  [0, 1].forEach(function (f) {
    var vals = Array.from(new Set(D.map(function (r) { return r[f]; }))).sort(function (a, b) { return a - b; });
    for (var i = 0; i + 1 < vals.length; i++) {
      var t = (vals[i] + vals[i + 1]) / 2;
      var L = D.filter(function (r) { return r[f] <= t; }), R = D.filter(function (r) { return r[f] > t; });
      var kL = L.filter(function (r) { return r[2]; }).length, kR = R.filter(function (r) { return r[2]; }).length;
      var hL = H(kL, L.length), hR = H(kR, R.length);
      var w = (L.length * hL + R.length * hR) / D.length;
      cands.push({f: f, t: t, nL: L.length, kL: kL, nR: R.length, kR: kR, hL: hL, hR: hR, w: w, g: 1 - w});
    }
  });
  var best = cands.reduce(function (a, c) { return c.g > a.g ? c : a; });
  var st = {f: 0, i: 5};
  var P = {x0: 60, y0: 390, kx: 20, ky: 32};
  function X(h) { return P.x0 + h * P.kx; }
  function Y(a) { return P.y0 - a * P.ky; }
  function num(v) { return String(v).replace('.', '.'); }
  function list() { return cands.filter(function (c) { return c.f === st.f; }); }
  function drawPlane(c) {
    while (svg.firstChild) svg.removeChild(svg.firstChild);
    svg.appendChild(el('rect', {x: 0, y: 0, width: 520, height: 450, fill: '#FFFFFF'}));
    var W = 22 * P.kx, Hh = 10 * P.ky;
    svg.appendChild(el('rect', {x: P.x0, y: Y(10), width: W, height: Hh, fill: '#FFFFFF', stroke: '#D8D4C8'}));
    var tint = function (k, n) { return n === 0 ? '#FFFFFF' : (k === n ? '#EEF6E2' : (k === 0 ? '#FCE9E9' : '#F7F4EC')); };
    if (c.f === 0) {
      svg.appendChild(el('rect', {x: P.x0, y: Y(10), width: X(c.t) - P.x0, height: Hh, fill: tint(c.kL, c.nL)}));
      svg.appendChild(el('rect', {x: X(c.t), y: Y(10), width: X(22) - X(c.t), height: Hh, fill: tint(c.kR, c.nR)}));
      svg.appendChild(el('line', {x1: X(c.t), y1: Y(10), x2: X(c.t), y2: P.y0, stroke: '#C29E08', 'stroke-width': 3}));
    } else {
      svg.appendChild(el('rect', {x: P.x0, y: Y(c.t), width: W, height: P.y0 - Y(c.t), fill: tint(c.kL, c.nL)}));
      svg.appendChild(el('rect', {x: P.x0, y: Y(10), width: W, height: Y(c.t) - Y(10), fill: tint(c.kR, c.nR)}));
      svg.appendChild(el('line', {x1: P.x0, y1: Y(c.t), x2: X(22), y2: Y(c.t), stroke: '#C29E08', 'stroke-width': 3}));
    }
    for (var h = 0; h <= 20; h += 4) svg.appendChild(el('text', {x: X(h), y: P.y0 + 20, 'text-anchor': 'middle', 'font-size': 13, fill: '#5E5850'}, String(h)));
    for (var a = 0; a <= 10; a += 2) svg.appendChild(el('text', {x: P.x0 - 9, y: Y(a) + 5, 'text-anchor': 'end', 'font-size': 13, fill: '#5E5850'}, String(a)));
    svg.appendChild(el('text', {x: X(11), y: P.y0 + 42, 'text-anchor': 'middle', 'font-size': 14, fill: '#5E5850'}, 'study hours'));
    var lab = el('text', {x: 22, y: Y(5), 'text-anchor': 'middle', 'font-size': 14, fill: '#5E5850', transform: 'rotate(-90 22 ' + Y(5) + ')'}, 'absences');
    svg.appendChild(lab);
    D.forEach(function (r, i) {
      svg.appendChild(el('circle', {cx: X(r[0]), cy: Y(r[1]), r: 11.5, fill: r[2] ? '#73B222' : '#C30B0A', stroke: '#FFFFFF', 'stroke-width': 1.5}));
      svg.appendChild(el('text', {x: X(r[0]), y: Y(r[1]) + 4.5, 'text-anchor': 'middle', 'font-size': 12, 'font-weight': 700, fill: '#FFFFFF'}, String(i + 1)));
    });
    var lbl = NAMES[c.f] + ' = ' + num(c.t);
    if (c.f === 0) svg.appendChild(el('text', {x: X(c.t), y: Y(10) - 8, 'text-anchor': 'middle', 'font-size': 13, 'font-weight': 700, fill: '#8F7406'}, lbl));
    else svg.appendChild(el('text', {x: X(22) - 6, y: Y(c.t) - 7, 'text-anchor': 'end', 'font-size': 13, 'font-weight': 700, fill: '#8F7406'}, lbl));
  }
  var bars = document.getElementById('splitBars');
  function drawBars(c) {
    while (bars.firstChild) bars.removeChild(bars.firstChild);
    bars.appendChild(el('rect', {x: 0, y: 0, width: 900, height: 200, fill: '#FFFFFF'}));
    var base = 150, k = 175;
    bars.appendChild(el('line', {x1: 30, y1: base, x2: 890, y2: base, stroke: '#D8D4C8'}));
    cands.forEach(function (q, j) {
      var x = q.f === 0 ? 50 + j * 50 : 50 + 9 * 50 + 40 + (j - 9) * 50;
      var on = q === c, isBest = q === best;
      var r = el('rect', {x: x, y: base - q.g * k - 1, width: 34, height: q.g * k + 1, rx: 3, 'class': 'bar',
                          fill: on ? '#C29E08' : (isBest ? '#E2CF84' : '#D9D4C9')});
      r.addEventListener('click', function () { st.f = q.f; st.i = list().indexOf(q); sync(); });
      bars.appendChild(r);
      bars.appendChild(el('text', {x: x + 17, y: base - q.g * k - 7, 'text-anchor': 'middle', 'font-size': 11,
                                   'font-weight': on ? 700 : 400, fill: on ? '#8F7406' : '#5E5850'}, fmt(q.g, 3)));
      bars.appendChild(el('text', {x: x + 17, y: base + 16, 'text-anchor': 'middle', 'font-size': 12, fill: '#5E5850'}, num(q.t)));
    });
    bars.appendChild(el('text', {x: 50 + 4 * 50 + 17, y: base + 38, 'text-anchor': 'middle', 'font-size': 13, 'font-weight': 700, fill: '#5E5850'}, 'hours thresholds'));
    bars.appendChild(el('text', {x: 540 + 3 * 50 + 17, y: base + 38, 'text-anchor': 'middle', 'font-size': 13, 'font-weight': 700, fill: '#5E5850'}, 'absences thresholds'));
    bars.appendChild(el('text', {x: 30, y: 18, 'font-size': 13, fill: '#5E5850'}, 'information gain; the pale yellow bar is the best threshold'));
  }
  function sync() {
    var L = list();
    var range = document.getElementById('splitR');
    range.max = L.length - 1;
    st.i = Math.max(0, Math.min(L.length - 1, st.i));
    range.value = st.i;
    document.querySelectorAll('#splitLive [data-f]').forEach(function (b) { b.setAttribute('aria-pressed', String(+b.getAttribute('data-f') === st.f)); });
    var c = L[st.i];
    document.getElementById('splitT').textContent = NAMES[c.f] + ' ≤ ' + num(c.t);
    document.getElementById('splitL').textContent = c.kL + ' of ' + c.nL + '\nH = ' + fmt(c.hL, 3);
    document.getElementById('splitRt').textContent = c.kR + ' of ' + c.nR + '\nH = ' + fmt(c.hR, 3);
    document.getElementById('splitLcap').textContent = 'left (≤): passed';
    document.getElementById('splitRcap').textContent = 'right (>): passed';
    document.getElementById('splitW').textContent = fmt(c.w, 3);
    document.getElementById('splitG').textContent = fmt(c.g, 3) + (c === best ? '  ★ best' : '');
    var src = 'IG = 1 - \\tfrac{' + c.nL + '}{10}\\cdot ' + fmt(c.hL, 3).replace(',', '.') + ' - \\tfrac{' + c.nR + '}{10}\\cdot '
            + fmt(c.hR, 3).replace(',', '.') + ' = ' + fmt(c.g, 3).replace(',', '.');
    tex(document.getElementById('splitFormula'), src, 'IG = ' + fmt(c.g, 3));
    drawPlane(c);
    drawBars(c);
  }
  document.getElementById('splitR').addEventListener('input', function (ev) { st.i = +ev.target.value; sync(); });
  document.querySelectorAll('#splitLive [data-f]').forEach(function (b) {
    b.addEventListener('click', function () { var f = +b.getAttribute('data-f'); if (f !== st.f) { st.f = f; st.i = 0; } sync(); });
  });
  sync();
})();
</script>

<p>
  The bars show that the hours thresholds are stronger overall than the absences thresholds, and the best of all is “hours ≤ 13”. Second place is shared by “hours ≤ 7” and “hours ≤ 15” with a gain of 0.396: the first separates three students who failed on the left, the second three students who passed on the right. The weakest is “absences ≤ 5.5”, 0.035: on both sides of it the classes are mixed almost as much as in the root.
</p>

## Part 5. The tree grows recursively

<p>
  Once the root question is chosen, the students go down two branches, and each branch becomes a new problem of the same kind: there is a group of students, and we need to find the best question for it. This is recursion, and it stops when there is nothing left to split or no reason to split.
</p>

<div class="stage" id="stageGrow" tabindex="0">
  <div class="stage-figure">
<svg id="dtGrow" viewBox="0 0 960 500" role="img" aria-label="Recursive building: threshold search at the root, then in the left node, then stopping"><style>#dtGrow { font-family: Helvetica, Arial, sans-serif; }</style>
<text x="40" y="30" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">gain for each threshold in the node</text>
<text x="575" y="30" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">tree</text>
<g data-key="bars0" data-only="1"><text x="40" y="52" font-size="13" fill="#111111" text-anchor="start" font-weight="400">root: 10 students, 16 thresholds</text><text x="150" y="83" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">hours ≤ 3</text><rect x="160" y="71" width="51.86" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="217.86" y="83" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0.108</text><text x="150" y="105" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">hours ≤ 5</text><rect x="160" y="93" width="113.5" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="279.5" y="105" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0.236</text><text x="150" y="127" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">hours ≤ 7</text><rect x="160" y="115" width="189.99" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="355.99" y="127" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0.396</text><text x="150" y="149" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">hours ≤ 9</text><rect x="160" y="137" width="59.77" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="225.77" y="149" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0.125</text><text x="150" y="171" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">hours ≤ 11</text><rect x="160" y="159" width="133.47" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="299.47" y="171" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0.278</text><text x="150" y="193" font-size="13" fill="#111111" text-anchor="end" font-weight="700">hours ≤ 13</text><rect x="160" y="181" width="292.79" height="14" rx="2" fill="#C29E08" stroke="none" stroke-width="0"/><text x="458.79" y="193" font-size="12" fill="#8F7406" text-anchor="start" font-weight="700">0.610</text><text x="150" y="215" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">hours ≤ 15</text><rect x="160" y="203" width="189.99" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="355.99" y="215" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0.396</text><text x="150" y="237" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">hours ≤ 17</text><rect x="160" y="225" width="113.5" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="279.5" y="237" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0.236</text><text x="150" y="259" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">hours ≤ 19</text><rect x="160" y="247" width="51.86" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="217.86" y="259" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0.108</text><text x="150" y="281" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">absences ≤ 1.5</text><rect x="160" y="269" width="51.86" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="217.86" y="281" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0.108</text><text x="150" y="303" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">absences ≤ 2.5</text><rect x="160" y="291" width="113.5" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="279.5" y="303" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0.236</text><text x="150" y="325" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">absences ≤ 3.5</text><rect x="160" y="313" width="59.77" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="225.77" y="325" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0.125</text><text x="150" y="347" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">absences ≤ 4.5</text><rect x="160" y="335" width="59.77" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="225.77" y="347" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0.125</text><text x="150" y="369" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">absences ≤ 5.5</text><rect x="160" y="357" width="16.73" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="182.73" y="369" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0.035</text><text x="150" y="391" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">absences ≤ 6.5</text><rect x="160" y="379" width="113.5" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="279.5" y="391" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0.236</text><text x="150" y="413" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">absences ≤ 7.5</text><rect x="160" y="401" width="51.86" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="217.86" y="413" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0.108</text></g>
<g data-key="bars1" data-only="1"><text x="40" y="52" font-size="13" fill="#111111" text-anchor="start" font-weight="400">left node: 6 students, 10 thresholds</text><text x="150" y="83" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">hours ≤ 3</text><rect x="160" y="71" width="23.24" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="189.24" y="83" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0.048</text><text x="150" y="105" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">hours ≤ 5</text><rect x="160" y="93" width="52.4" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="218.4" y="105" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0.109</text><text x="150" y="127" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">hours ≤ 7</text><rect x="160" y="115" width="91.62" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="257.62" y="127" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0.191</text><text x="150" y="149" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">hours ≤ 9</text><rect x="160" y="137" width="52.4" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="218.4" y="149" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0.109</text><text x="150" y="171" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">hours ≤ 11</text><rect x="160" y="159" width="23.24" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="189.24" y="171" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0.048</text><text x="150" y="193" font-size="13" fill="#111111" text-anchor="end" font-weight="700">absences ≤ 2</text><rect x="160" y="181" width="312.01" height="14" rx="2" fill="#C29E08" stroke="none" stroke-width="0"/><text x="478.01" y="193" font-size="12" fill="#8F7406" text-anchor="start" font-weight="700">0.650</text><text x="150" y="215" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">absences ≤ 3.5</text><rect x="160" y="203" width="152.01" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="318.01" y="215" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0.317</text><text x="150" y="237" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">absences ≤ 4.5</text><rect x="160" y="225" width="91.62" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="257.62" y="237" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0.191</text><text x="150" y="259" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">absences ≤ 6</text><rect x="160" y="247" width="52.4" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="218.4" y="259" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0.109</text><text x="150" y="281" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">absences ≤ 7.5</text><rect x="160" y="269" width="23.24" height="14" rx="2" fill="#CFCAC0" stroke="none" stroke-width="0"/><text x="189.24" y="281" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">0.048</text></g>
<g data-key="rules" data-only="1"><rect x="40" y="80" width="470" height="74" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="58" y="110" font-size="15" fill="#111111" text-anchor="start" font-weight="700">the node is pure: entropy is zero</text><text x="58" y="134" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">nothing to split</text><rect x="40" y="172" width="470" height="74" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="58" y="202" font-size="15" fill="#111111" text-anchor="start" font-weight="700">max_depth has been reached</text><text x="58" y="226" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">the tree does not grow further down</text><rect x="40" y="264" width="470" height="74" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="58" y="294" font-size="15" fill="#111111" text-anchor="start" font-weight="700">fewer than min_samples_split in the node</text><text x="58" y="318" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">too few objects for a question</text><rect x="40" y="356" width="470" height="74" rx="10" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><text x="58" y="386" font-size="15" fill="#111111" text-anchor="start" font-weight="700">gain below min_impurity_decrease</text><text x="58" y="410" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">the best question gives almost nothing</text></g>
<g data-key="root"><rect x="650" y="64" width="220" height="62" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="760" y="89" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">hours ≤ 13 ?</text><circle cx="701.5" cy="109" r="5" fill="#73B222"/><circle cx="714.5" cy="109" r="5" fill="#73B222"/><circle cx="727.5" cy="109" r="5" fill="#73B222"/><circle cx="740.5" cy="109" r="5" fill="#73B222"/><circle cx="753.5" cy="109" r="5" fill="#73B222"/><circle cx="766.5" cy="109" r="5" fill="#C30B0A"/><circle cx="779.5" cy="109" r="5" fill="#C30B0A"/><circle cx="792.5" cy="109" r="5" fill="#C30B0A"/><circle cx="805.5" cy="109" r="5" fill="#C30B0A"/><circle cx="818.5" cy="109" r="5" fill="#C30B0A"/><text x="642" y="100" font-size="13" fill="#5E5850" text-anchor="end" font-weight="700">H = 1</text></g>
<g data-key="e1" data-only="1"><line x1="760" y1="126" x2="680" y2="204" stroke="#A8A296" stroke-width="1.6"/><text x="704" y="169" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">yes</text><line x1="760" y1="126" x2="883" y2="204" stroke="#A8A296" stroke-width="1.6"/><text x="837.5" y="169" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">no</text></g>
<g data-key="R1" data-only="1"><rect x="827" y="204" width="112" height="62" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="883" y="229" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">leaf · passed</text><circle cx="863.5" cy="249" r="5" fill="#73B222"/><circle cx="876.5" cy="249" r="5" fill="#73B222"/><circle cx="889.5" cy="249" r="5" fill="#73B222"/><circle cx="902.5" cy="249" r="5" fill="#73B222"/><text x="883" y="285" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">H = 0</text></g>
<g data-key="L0" data-only="1"><rect x="585" y="204" width="190" height="62" rx="10" fill="#FFFFFF" stroke="#A8A296" stroke-width="1.6"/><text x="680" y="229" font-size="15" fill="#5E5850" text-anchor="middle" font-weight="700">6 students</text><circle cx="647.5" cy="249" r="5" fill="#73B222"/><circle cx="660.5" cy="249" r="5" fill="#C30B0A"/><circle cx="673.5" cy="249" r="5" fill="#C30B0A"/><circle cx="686.5" cy="249" r="5" fill="#C30B0A"/><circle cx="699.5" cy="249" r="5" fill="#C30B0A"/><circle cx="712.5" cy="249" r="5" fill="#C30B0A"/><text x="577" y="240" font-size="13" fill="#5E5850" text-anchor="end" font-weight="700">H = 0.650</text></g>
<g data-key="L1" data-only="1"><rect x="585" y="204" width="190" height="62" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="680" y="229" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">absences ≤ 2 ?</text><circle cx="647.5" cy="249" r="5" fill="#73B222"/><circle cx="660.5" cy="249" r="5" fill="#C30B0A"/><circle cx="673.5" cy="249" r="5" fill="#C30B0A"/><circle cx="686.5" cy="249" r="5" fill="#C30B0A"/><circle cx="699.5" cy="249" r="5" fill="#C30B0A"/><circle cx="712.5" cy="249" r="5" fill="#C30B0A"/><text x="577" y="240" font-size="13" fill="#5E5850" text-anchor="end" font-weight="700">H = 0.650</text></g>
<g data-key="e2" data-only="1"><line x1="680" y1="266" x2="612" y2="341" stroke="#A8A296" stroke-width="1.6"/><text x="630" y="307.5" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">yes</text><line x1="680" y1="266" x2="754" y2="341" stroke="#A8A296" stroke-width="1.6"/><text x="733" y="307.5" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">no</text></g>
<g data-key="lv" data-only="1"><rect x="552" y="341" width="120" height="62" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="612" y="366" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">leaf · passed</text><circle cx="612" cy="386" r="5" fill="#73B222"/><rect x="684" y="341" width="140" height="62" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="754" y="366" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">leaf · failed</text><circle cx="728" cy="386" r="5" fill="#C30B0A"/><circle cx="741" cy="386" r="5" fill="#C30B0A"/><circle cx="754" cy="386" r="5" fill="#C30B0A"/><circle cx="767" cy="386" r="5" fill="#C30B0A"/><circle cx="780" cy="386" r="5" fill="#C30B0A"/><text x="612" y="422" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">H = 0</text><text x="754" y="422" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="700">H = 0</text></g>
<text x="40" y="490" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">yellow bar: the best threshold in the node · gray: the other candidates</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="bars0 root" data-focus="bars0 root">
      <div class="step-kicker">Step 1 · the root</div>
      <h4>At the root we try all 16 thresholds</h4>
      <p>On the left is the gain for each candidate threshold: 9 thresholds for hours and 7 for absences. These are the same numbers as in the interactive above. The best is “hours ≤ 13” with a gain of 0.610; the next ones, “hours ≤ 7” and “hours ≤ 15”, give 0.396 each.</p>
<p>The root gets the winning question, the students go down two branches, and from there we treat each branch the same way as the root.</p>
    </div>
    <div class="step-panel" data-on="root e1 L0 R1" data-focus="R1">
      <div class="step-kicker">Step 2 · the right branch</div>
      <h4>A pure node becomes a leaf right away</h4>
      <p>Four students went to the right branch, and all of them passed. The entropy is zero, and no question can reduce it further: the gain of any threshold here is zero.</p>
<p>The node becomes a leaf with the answer “passed”. This is the first stopping condition: the node is pure.</p>
    </div>
    <div class="step-panel" data-on="bars1 root e1 L1 R1" data-focus="bars1 L1">
      <div class="step-kicker">Step 3 · the left branch</div>
      <h4>The left node: the same procedure on six students</h4>
      <p>The left branch has six students, and its entropy is 0.650. We search the thresholds again, but only over these students: 5 candidates for hours and also 5 for absences.</p>
<p>The winner is “absences ≤ 2” with a gain of 0.650, equal to the whole entropy of the node: both resulting groups are pure. The hours thresholds give at most 0.191 here: student 4, with 8 hours, stands among students who failed, and a vertical line cannot separate this student.</p>
    </div>
    <div class="step-panel" data-on="root e1 L1 R1 e2 lv" data-focus="lv">
      <div class="step-kicker">Step 4 · leaves</div>
      <h4>All leaves are pure, growth is over</h4>
      <p>Both new groups are pure, their entropy is zero, and they become leaves. The recursion is finished: there is nothing left to split in any node.</p>
<p>The whole algorithm fits in three lines: find the best threshold by trying them all, split the students, repeat for each half. It is greedy: in each node it picks the best question for that node, not for the tree as a whole. Going through all possible whole trees would take too long.</p>
    </div>
    <div class="step-panel" data-on="root e1 L1 R1 e2 lv rules" data-focus="rules">
      <div class="step-kicker">Step 5 · when to stop</div>
      <h4>Node purity is not the only condition</h4>
      <p>If we wait for all leaves to become pure, the tree can keep growing until leaves hold a single student each. So libraries have more stopping conditions, which are set in advance as hyperparameters.</p>
<p>The names on the left come from <code>sklearn</code>. Its defaults are <code>max_depth=None</code> and <code>min_samples_split=2</code>, so the tree grows until the leaves are pure. Part 7 will show why this should be limited.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p>
  In words, the algorithm looks like this. The scheme where each question gives two branches is called CART, and <code>sklearn</code> implements it. The earlier ID3 is designed for categorical features and splits a node into as many branches as the feature has values.
</p>

<ol>
  <li>If the node is pure or another stopping condition applies, make it a leaf that answers with the majority.</li>
  <li>Otherwise, compute the information gain for every feature and every candidate threshold.</li>
  <li>Take the threshold with the largest gain and split the objects into two groups.</li>
  <li>Repeat everything from step 1 for each group.</li>
</ol>

<p>
  Let us estimate the cost. In a node with <span class="math-inline" data-tex="n"></span> objects and <span class="math-inline" data-tex="d"></span> features there are at most <span class="math-inline" data-tex="d(n-1)"></span> thresholds. If the objects are sorted by each feature in advance, all thresholds of one feature can be checked in a single pass: when the threshold moves by one position, one object goes from the right group to the left one, and the class counts change by one.
</p>

## Part 6. The Gini index instead of entropy

<p>
  Entropy is not the only measure of impurity. <code>sklearn</code> uses the Gini index by default, and its formula is simpler.
</p>

<div class="stage" id="stageGini" tabindex="0">
  <div class="stage-figure">
<svg id="dtGini" viewBox="0 0 960 500" role="img" aria-label="Entropy and the Gini index as functions of the share of students who passed in a node"><style>#dtGini { font-family: Helvetica, Arial, sans-serif; }</style>
<text x="40" y="30" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">node impurity as a function of the share who passed</text>
<g data-key="ax"><rect x="80" y="90" width="420" height="320" rx="0" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><line x1="80" y1="410" x2="80" y2="415" stroke="#5E5850" stroke-width="1"/><text x="80" y="431" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">0</text><line x1="185" y1="410" x2="185" y2="415" stroke="#5E5850" stroke-width="1"/><text x="185" y="431" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">0.25</text><line x1="290" y1="410" x2="290" y2="415" stroke="#5E5850" stroke-width="1"/><text x="290" y="431" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">0.5</text><line x1="395" y1="410" x2="395" y2="415" stroke="#5E5850" stroke-width="1"/><text x="395" y="431" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">0.75</text><line x1="500" y1="410" x2="500" y2="415" stroke="#5E5850" stroke-width="1"/><text x="500" y="431" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">1</text><line x1="75" y1="410" x2="80" y2="410" stroke="#5E5850" stroke-width="1"/><text x="71" y="415" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">0</text><line x1="75" y1="330" x2="80" y2="330" stroke="#5E5850" stroke-width="1"/><text x="71" y="335" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">0.25</text><line x1="75" y1="250" x2="80" y2="250" stroke="#5E5850" stroke-width="1"/><text x="71" y="255" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">0.5</text><line x1="75" y1="170" x2="80" y2="170" stroke="#5E5850" stroke-width="1"/><text x="71" y="175" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">0.75</text><line x1="75" y1="90" x2="80" y2="90" stroke="#5E5850" stroke-width="1"/><text x="71" y="95" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">1</text><text x="290" y="454" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">share passed in the node p</text></g>
<g data-key="cH"><path d="M 80 410 L 82.1 395.47 L 84.2 384.15 L 86.3 374.04 L 88.4 364.74 L 90.5 356.03 L 92.6 347.79 L 94.7 339.96 L 96.8 332.47 L 98.9 325.28 L 101 318.35 L 103.1 311.67 L 105.2 305.22 L 107.3 298.97 L 109.4 292.9 L 111.5 287.02 L 113.6 281.3 L 115.7 275.74 L 117.8 270.33 L 119.9 265.06 L 122 259.92 L 124.1 254.91 L 126.2 250.03 L 128.3 245.26 L 130.4 240.6 L 132.5 236.06 L 134.6 231.62 L 136.7 227.28 L 138.8 223.04 L 140.9 218.9 L 143 214.85 L 145.1 210.89 L 147.2 207.02 L 149.3 203.24 L 151.4 199.53 L 153.5 195.91 L 155.6 192.38 L 157.7 188.91 L 159.8 185.53 L 161.9 182.22 L 164 178.98 L 166.1 175.82 L 168.2 172.73 L 170.3 169.7 L 172.4 166.75 L 174.5 163.86 L 176.6 161.04 L 178.7 158.28 L 180.8 155.59 L 182.9 152.96 L 185 150.39 L 187.1 147.89 L 189.2 145.44 L 191.3 143.06 L 193.4 140.73 L 195.5 138.46 L 197.6 136.26 L 199.7 134.1 L 201.8 132.01 L 203.9 129.97 L 206 127.99 L 208.1 126.06 L 210.2 124.18 L 212.3 122.36 L 214.4 120.6 L 216.5 118.88 L 218.6 117.22 L 220.7 115.61 L 222.8 114.06 L 224.9 112.55 L 227 111.1 L 229.1 109.69 L 231.2 108.34 L 233.3 107.04 L 235.4 105.78 L 237.5 104.58 L 239.6 103.43 L 241.7 102.32 L 243.8 101.26 L 245.9 100.26 L 248 99.3 L 250.1 98.38 L 252.2 97.52 L 254.3 96.7 L 256.4 95.93 L 258.5 95.21 L 260.6 94.54 L 262.7 93.91 L 264.8 93.33 L 266.9 92.8 L 269 92.31 L 271.1 91.87 L 273.2 91.48 L 275.3 91.13 L 277.4 90.83 L 279.5 90.58 L 281.6 90.37 L 283.7 90.21 L 285.8 90.09 L 287.9 90.02 L 290 90 L 292.1 90.02 L 294.2 90.09 L 296.3 90.21 L 298.4 90.37 L 300.5 90.58 L 302.6 90.83 L 304.7 91.13 L 306.8 91.48 L 308.9 91.87 L 311 92.31 L 313.1 92.8 L 315.2 93.33 L 317.3 93.91 L 319.4 94.54 L 321.5 95.21 L 323.6 95.93 L 325.7 96.7 L 327.8 97.52 L 329.9 98.38 L 332 99.3 L 334.1 100.26 L 336.2 101.26 L 338.3 102.32 L 340.4 103.43 L 342.5 104.58 L 344.6 105.78 L 346.7 107.04 L 348.8 108.34 L 350.9 109.69 L 353 111.1 L 355.1 112.55 L 357.2 114.06 L 359.3 115.61 L 361.4 117.22 L 363.5 118.88 L 365.6 120.6 L 367.7 122.36 L 369.8 124.18 L 371.9 126.06 L 374 127.99 L 376.1 129.97 L 378.2 132.01 L 380.3 134.1 L 382.4 136.26 L 384.5 138.46 L 386.6 140.73 L 388.7 143.06 L 390.8 145.44 L 392.9 147.89 L 395 150.39 L 397.1 152.96 L 399.2 155.59 L 401.3 158.28 L 403.4 161.04 L 405.5 163.86 L 407.6 166.75 L 409.7 169.7 L 411.8 172.73 L 413.9 175.82 L 416 178.98 L 418.1 182.22 L 420.2 185.53 L 422.3 188.91 L 424.4 192.38 L 426.5 195.91 L 428.6 199.53 L 430.7 203.24 L 432.8 207.02 L 434.9 210.89 L 437 214.85 L 439.1 218.9 L 441.2 223.04 L 443.3 227.28 L 445.4 231.62 L 447.5 236.06 L 449.6 240.6 L 451.7 245.26 L 453.8 250.03 L 455.9 254.91 L 458 259.92 L 460.1 265.06 L 462.2 270.33 L 464.3 275.74 L 466.4 281.3 L 468.5 287.02 L 470.6 292.9 L 472.7 298.97 L 474.8 305.22 L 476.9 311.67 L 479 318.35 L 481.1 325.28 L 483.2 332.47 L 485.3 339.96 L 487.4 347.79 L 489.5 356.03 L 491.6 364.74 L 493.7 374.04 L 495.8 384.15 L 497.9 395.47 L 500 410" fill="none" stroke="#3576C0" stroke-width="3"/><circle cx="150" cy="201.99" r="6" fill="#3576C0" stroke="#FFFFFF" stroke-width="1.5"/><circle cx="290" cy="90" r="6" fill="#3576C0" stroke="#FFFFFF" stroke-width="1.5"/><circle cx="500" cy="410" r="6" fill="#3576C0" stroke="#FFFFFF" stroke-width="1.5"/><foreignObject x="250" y="58" width="80" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#2A5E9B;font-weight:700" data-tex="H(p)"></div></foreignObject><text x="140" y="191.99" font-size="13" fill="#2A5E9B" text-anchor="end" font-weight="700">0.650</text></g>
<g data-key="cG" data-only="1"><path d="M 80 410 L 82.1 406.82 L 84.2 403.66 L 86.3 400.54 L 88.4 397.46 L 90.5 394.4 L 92.6 391.38 L 94.7 388.38 L 96.8 385.42 L 98.9 382.5 L 101 379.6 L 103.1 376.74 L 105.2 373.9 L 107.3 371.1 L 109.4 368.34 L 111.5 365.6 L 113.6 362.9 L 115.7 360.22 L 117.8 357.58 L 119.9 354.98 L 122 352.4 L 124.1 349.86 L 126.2 347.34 L 128.3 344.86 L 130.4 342.42 L 132.5 340 L 134.6 337.62 L 136.7 335.26 L 138.8 332.94 L 140.9 330.66 L 143 328.4 L 145.1 326.18 L 147.2 323.98 L 149.3 321.82 L 151.4 319.7 L 153.5 317.6 L 155.6 315.54 L 157.7 313.5 L 159.8 311.5 L 161.9 309.54 L 164 307.6 L 166.1 305.7 L 168.2 303.82 L 170.3 301.98 L 172.4 300.18 L 174.5 298.4 L 176.6 296.66 L 178.7 294.94 L 180.8 293.26 L 182.9 291.62 L 185 290 L 187.1 288.42 L 189.2 286.86 L 191.3 285.34 L 193.4 283.86 L 195.5 282.4 L 197.6 280.98 L 199.7 279.58 L 201.8 278.22 L 203.9 276.9 L 206 275.6 L 208.1 274.34 L 210.2 273.1 L 212.3 271.9 L 214.4 270.74 L 216.5 269.6 L 218.6 268.5 L 220.7 267.42 L 222.8 266.38 L 224.9 265.38 L 227 264.4 L 229.1 263.46 L 231.2 262.54 L 233.3 261.66 L 235.4 260.82 L 237.5 260 L 239.6 259.22 L 241.7 258.46 L 243.8 257.74 L 245.9 257.06 L 248 256.4 L 250.1 255.78 L 252.2 255.18 L 254.3 254.62 L 256.4 254.1 L 258.5 253.6 L 260.6 253.14 L 262.7 252.7 L 264.8 252.3 L 266.9 251.94 L 269 251.6 L 271.1 251.3 L 273.2 251.02 L 275.3 250.78 L 277.4 250.58 L 279.5 250.4 L 281.6 250.26 L 283.7 250.14 L 285.8 250.06 L 287.9 250.02 L 290 250 L 292.1 250.02 L 294.2 250.06 L 296.3 250.14 L 298.4 250.26 L 300.5 250.4 L 302.6 250.58 L 304.7 250.78 L 306.8 251.02 L 308.9 251.3 L 311 251.6 L 313.1 251.94 L 315.2 252.3 L 317.3 252.7 L 319.4 253.14 L 321.5 253.6 L 323.6 254.1 L 325.7 254.62 L 327.8 255.18 L 329.9 255.78 L 332 256.4 L 334.1 257.06 L 336.2 257.74 L 338.3 258.46 L 340.4 259.22 L 342.5 260 L 344.6 260.82 L 346.7 261.66 L 348.8 262.54 L 350.9 263.46 L 353 264.4 L 355.1 265.38 L 357.2 266.38 L 359.3 267.42 L 361.4 268.5 L 363.5 269.6 L 365.6 270.74 L 367.7 271.9 L 369.8 273.1 L 371.9 274.34 L 374 275.6 L 376.1 276.9 L 378.2 278.22 L 380.3 279.58 L 382.4 280.98 L 384.5 282.4 L 386.6 283.86 L 388.7 285.34 L 390.8 286.86 L 392.9 288.42 L 395 290 L 397.1 291.62 L 399.2 293.26 L 401.3 294.94 L 403.4 296.66 L 405.5 298.4 L 407.6 300.18 L 409.7 301.98 L 411.8 303.82 L 413.9 305.7 L 416 307.6 L 418.1 309.54 L 420.2 311.5 L 422.3 313.5 L 424.4 315.54 L 426.5 317.6 L 428.6 319.7 L 430.7 321.82 L 432.8 323.98 L 434.9 326.18 L 437 328.4 L 439.1 330.66 L 441.2 332.94 L 443.3 335.26 L 445.4 337.62 L 447.5 340 L 449.6 342.42 L 451.7 344.86 L 453.8 347.34 L 455.9 349.86 L 458 352.4 L 460.1 354.98 L 462.2 357.58 L 464.3 360.22 L 466.4 362.9 L 468.5 365.6 L 470.6 368.34 L 472.7 371.1 L 474.8 373.9 L 476.9 376.74 L 479 379.6 L 481.1 382.5 L 483.2 385.42 L 485.3 388.38 L 487.4 391.38 L 489.5 394.4 L 491.6 397.46 L 493.7 400.54 L 495.8 403.66 L 497.9 406.82 L 500 410" fill="none" stroke="#8F7406" stroke-width="3"/><circle cx="150" cy="321.11" r="6" fill="#8F7406" stroke="#FFFFFF" stroke-width="1.5"/><circle cx="290" cy="250" r="6" fill="#8F7406" stroke="#FFFFFF" stroke-width="1.5"/><circle cx="500" cy="410" r="6" fill="#8F7406" stroke="#FFFFFF" stroke-width="1.5"/><foreignObject x="250" y="258" width="80" height="28"><div xmlns="http://www.w3.org/1999/xhtml" class="svg-math svg-math-fit svg-math-center" style="font-size:15px;color:#8F7406;font-weight:700" data-tex="G(p)"></div></foreignObject><text x="162" y="339.11" font-size="13" fill="#8F7406" text-anchor="start" font-weight="700">0.278</text></g>
<g data-key="c2G" data-only="1"><path d="M 80 410 L 82.1 403.63 L 84.2 397.33 L 86.3 391.09 L 88.4 384.91 L 90.5 378.8 L 92.6 372.75 L 94.7 366.77 L 96.8 360.85 L 98.9 354.99 L 101 349.2 L 103.1 343.47 L 105.2 337.81 L 107.3 332.21 L 109.4 326.67 L 111.5 321.2 L 113.6 315.79 L 115.7 310.45 L 117.8 305.17 L 119.9 299.95 L 122 294.8 L 124.1 289.71 L 126.2 284.69 L 128.3 279.73 L 130.4 274.83 L 132.5 270 L 134.6 265.23 L 136.7 260.53 L 138.8 255.89 L 140.9 251.31 L 143 246.8 L 145.1 242.35 L 147.2 237.97 L 149.3 233.65 L 151.4 229.39 L 153.5 225.2 L 155.6 221.07 L 157.7 217.01 L 159.8 213.01 L 161.9 209.07 L 164 205.2 L 166.1 201.39 L 168.2 197.65 L 170.3 193.97 L 172.4 190.35 L 174.5 186.8 L 176.6 183.31 L 178.7 179.89 L 180.8 176.53 L 182.9 173.23 L 185 170 L 187.1 166.83 L 189.2 163.73 L 191.3 160.69 L 193.4 157.71 L 195.5 154.8 L 197.6 151.95 L 199.7 149.17 L 201.8 146.45 L 203.9 143.79 L 206 141.2 L 208.1 138.67 L 210.2 136.21 L 212.3 133.81 L 214.4 131.47 L 216.5 129.2 L 218.6 126.99 L 220.7 124.85 L 222.8 122.77 L 224.9 120.75 L 227 118.8 L 229.1 116.91 L 231.2 115.09 L 233.3 113.33 L 235.4 111.63 L 237.5 110 L 239.6 108.43 L 241.7 106.93 L 243.8 105.49 L 245.9 104.11 L 248 102.8 L 250.1 101.55 L 252.2 100.37 L 254.3 99.25 L 256.4 98.19 L 258.5 97.2 L 260.6 96.27 L 262.7 95.41 L 264.8 94.61 L 266.9 93.87 L 269 93.2 L 271.1 92.59 L 273.2 92.05 L 275.3 91.57 L 277.4 91.15 L 279.5 90.8 L 281.6 90.51 L 283.7 90.29 L 285.8 90.13 L 287.9 90.03 L 290 90 L 292.1 90.03 L 294.2 90.13 L 296.3 90.29 L 298.4 90.51 L 300.5 90.8 L 302.6 91.15 L 304.7 91.57 L 306.8 92.05 L 308.9 92.59 L 311 93.2 L 313.1 93.87 L 315.2 94.61 L 317.3 95.41 L 319.4 96.27 L 321.5 97.2 L 323.6 98.19 L 325.7 99.25 L 327.8 100.37 L 329.9 101.55 L 332 102.8 L 334.1 104.11 L 336.2 105.49 L 338.3 106.93 L 340.4 108.43 L 342.5 110 L 344.6 111.63 L 346.7 113.33 L 348.8 115.09 L 350.9 116.91 L 353 118.8 L 355.1 120.75 L 357.2 122.77 L 359.3 124.85 L 361.4 126.99 L 363.5 129.2 L 365.6 131.47 L 367.7 133.81 L 369.8 136.21 L 371.9 138.67 L 374 141.2 L 376.1 143.79 L 378.2 146.45 L 380.3 149.17 L 382.4 151.95 L 384.5 154.8 L 386.6 157.71 L 388.7 160.69 L 390.8 163.73 L 392.9 166.83 L 395 170 L 397.1 173.23 L 399.2 176.53 L 401.3 179.89 L 403.4 183.31 L 405.5 186.8 L 407.6 190.35 L 409.7 193.97 L 411.8 197.65 L 413.9 201.39 L 416 205.2 L 418.1 209.07 L 420.2 213.01 L 422.3 217.01 L 424.4 221.07 L 426.5 225.2 L 428.6 229.39 L 430.7 233.65 L 432.8 237.97 L 434.9 242.35 L 437 246.8 L 439.1 251.31 L 441.2 255.89 L 443.3 260.53 L 445.4 265.23 L 447.5 270 L 449.6 274.83 L 451.7 279.73 L 453.8 284.69 L 455.9 289.71 L 458 294.8 L 460.1 299.95 L 462.2 305.17 L 464.3 310.45 L 466.4 315.79 L 468.5 321.2 L 470.6 326.67 L 472.7 332.21 L 474.8 337.81 L 476.9 343.47 L 479 349.2 L 481.1 354.99 L 483.2 360.85 L 485.3 366.77 L 487.4 372.75 L 489.5 378.8 L 491.6 384.91 L 493.7 391.09 L 495.8 397.33 L 497.9 403.63 L 500 410" fill="none" stroke="#8F7406" stroke-width="2.2" stroke-dasharray="7 5"/><text x="441.2" y="243.89" font-size="13" fill="#8F7406" text-anchor="start" font-weight="700">2·G(p)</text></g>
<g data-key="tab" data-only="1"><text x="560" y="98" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">root threshold</text><text x="800" y="98" font-size="13" fill="#2A5E9B" text-anchor="end" font-weight="700">IG</text><text x="910" y="98" font-size="13" fill="#8F7406" text-anchor="end" font-weight="700">by Gini</text><line x1="560" y1="108" x2="920" y2="108" stroke="#D8D4C8" stroke-width="1"/><text x="560" y="134" font-size="14" fill="#111111" text-anchor="start" font-weight="700">hours ≤ 13</text><text x="800" y="134" font-size="14" fill="#2A5E9B" text-anchor="end" font-weight="700">0.610</text><text x="910" y="134" font-size="14" fill="#8F7406" text-anchor="end" font-weight="700">0.333</text><text x="560" y="164" font-size="14" fill="#111111" text-anchor="start" font-weight="400">hours ≤ 7</text><text x="800" y="164" font-size="14" fill="#2A5E9B" text-anchor="end" font-weight="400">0.396</text><text x="910" y="164" font-size="14" fill="#8F7406" text-anchor="end" font-weight="400">0.214</text><text x="560" y="194" font-size="14" fill="#111111" text-anchor="start" font-weight="400">hours ≤ 15</text><text x="800" y="194" font-size="14" fill="#2A5E9B" text-anchor="end" font-weight="400">0.396</text><text x="910" y="194" font-size="14" fill="#8F7406" text-anchor="end" font-weight="400">0.214</text><text x="560" y="224" font-size="14" fill="#111111" text-anchor="start" font-weight="400">hours ≤ 11</text><text x="800" y="224" font-size="14" fill="#2A5E9B" text-anchor="end" font-weight="400">0.278</text><text x="910" y="224" font-size="14" fill="#8F7406" text-anchor="end" font-weight="400">0.180</text><text x="560" y="254" font-size="14" fill="#111111" text-anchor="start" font-weight="400">hours ≤ 5</text><text x="800" y="254" font-size="14" fill="#2A5E9B" text-anchor="end" font-weight="400">0.236</text><text x="910" y="254" font-size="14" fill="#8F7406" text-anchor="end" font-weight="400">0.125</text><text x="560" y="284" font-size="14" fill="#111111" text-anchor="start" font-weight="400">hours ≤ 17</text><text x="800" y="284" font-size="14" fill="#2A5E9B" text-anchor="end" font-weight="400">0.236</text><text x="910" y="284" font-size="14" fill="#8F7406" text-anchor="end" font-weight="400">0.125</text><text x="560" y="318" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">and 10 more thresholds, same order</text><rect x="555" y="345" width="370" height="60" rx="12" fill="#F4FAEC" stroke="#73B222" stroke-width="1.5"/><text x="740" y="370" font-size="14" fill="#111111" text-anchor="middle" font-weight="400">both measures choose</text><text x="740" y="392" font-size="14" fill="#5F9420" text-anchor="middle" font-weight="700">the same tree</text></g>
<text x="40" y="490" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">blue curve: entropy · yellow: Gini · dots: shares who passed, 1/6, 1/2 and 1, in our nodes</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="ax cH" data-focus="cH">
      <div class="step-kicker">Step 1 · entropy</div>
      <h4>Entropy as a function of the share</h4>
      <p>For two classes the entropy depends on one number, the share of those who passed, <span class="math-inline" data-tex="p"></span>. At the ends, for <span class="math-inline" data-tex="p = 0"></span> and <span class="math-inline" data-tex="p = 1"></span>, it is zero; in the middle it reaches one.</p>
<p>The dots mark our nodes: a leaf with share 1, the root with share 1/2 and the left node with share 1/6, where the entropy is 0.650.</p>
    </div>
    <div class="step-panel" data-on="ax cH cG" data-focus="cG">
      <div class="step-kicker">Step 2 · the Gini index</div>
      <h4>Gini is computed without a logarithm</h4>
      <p>The Gini index equals the probability of being wrong if we take a random student from the node and give them the label of another random student from the same node:</p>
<div class="math-display" data-tex="G = 1 - \sum_k p_k^2 = 1 - p^2 - (1-p)^2"></div>
<p>For the left node <span class="math-inline" data-tex="G = 1 - (1/6)^2 - (5/6)^2 = 10/36 \approx 0.278"></span>. The curve has the same shape as entropy, but its maximum is 0.5 and not 1.</p>
    </div>
    <div class="step-panel" data-on="ax cH cG c2G" data-focus="c2G">
      <div class="step-kicker">Step 3 · comparing the shapes</div>
      <h4>Doubled Gini almost matches entropy</h4>
      <p>The dashed line shows <span class="math-inline" data-tex="2G"></span>. At the ends and in the middle it matches entropy exactly; in between it differs by at most 0.11 (the sides of the entropy curve are steeper).</p>
<p>So the two measures almost always rank thresholds in the same way. They mostly disagree when two thresholds give nearly the same gain anyway.</p>
    </div>
    <div class="step-panel" data-on="ax cH cG tab" data-focus="tab">
      <div class="step-kicker">Step 4 · choosing the threshold</div>
      <h4>On our data the winner is the same</h4>
      <p>On the right are the six best root thresholds by entropy gain, with the same gain computed with Gini. The numbers differ, the order is the same: “hours ≤ 13” is the best by both measures, with gains of 0.610 and 1/3.</p>
<p>The left node agrees too, “absences ≤ 2”, so the resulting tree is the same. In <code>sklearn</code> the default is <code>criterion="gini"</code>: this way there is no logarithm to compute.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p>
  The easiest way to see where the formula comes from is a square. Draw one student at random from the node, put them back, and draw another one. Both will have passed with probability <span class="math-inline" data-tex="p^2"></span>, both will have failed with probability <span class="math-inline" data-tex="(1-p)^2"></span>, and the outcomes will differ with probability <span class="math-inline" data-tex="2p(1-p)"></span>. If we draw a square with side 1 and cut both sides at the point <span class="math-inline" data-tex="p"></span>, these three probabilities become areas: a green corner, a red corner and two yellow rectangles. The Gini index equals the yellow area:
</p>

<div class="math-display" data-tex="G = 1 - p^2 - (1-p)^2 = 2p(1-p)"></div>

<p>
  For the left node after “hours ≤ 13” the share of those who passed is <span class="math-inline" data-tex="1/6"></span>, and <span class="math-inline" data-tex="G = 2 \cdot \tfrac{1}{6} \cdot \tfrac{5}{6} = \tfrac{10}{36}"></span>. In a pure node one of the pieces of the side has length zero, there are no yellow rectangles, and <span class="math-inline" data-tex="G = 0"></span>. The largest value, 0.5, is reached at <span class="math-inline" data-tex="p = 1/2"></span>, when the square is divided into four equal parts.
</p>

<p>
  The Gini gain is computed by the same scheme as information gain, with <span class="math-inline" data-tex="G"></span> in place of <span class="math-inline" data-tex="H"></span>:
</p>

<div class="math-display" data-tex="\Delta G = G(\text{parent}) - \frac{n_L}{n}G_L - \frac{n_R}{n}G_R = 0.5 - \frac{6}{10}\cdot\frac{10}{36} - \frac{4}{10}\cdot 0 = \frac{1}{3}"></div>

<p>
  Below is the same threshold search as in part 4, but with the detailed Gini calculation for both groups. Things to try: at the threshold “hours ≤ 13” the right square is entirely green, and the left one has a narrow yellow strip with area 10/36. At the threshold “hours ≤ 11” each group has five students with one from the other class, the squares are mirror images, <span class="math-inline" data-tex="G_L = G_R = 8/25 = 0.32"></span>, and the gain drops to 0.180. The weakest threshold, “absences ≤ 5.5”, gives 0.024: the squares of both groups are almost the same as the root’s.
</p>

<div class="dt-live" id="giniLive">
  <div class="dt-live-head"><strong>Interactive: searching thresholds by the Gini index</strong>
    <p>The same search over 16 thresholds, but impurity is measured with Gini. For each group you see the square of student pairs: its yellow part is the Gini index. At the bottom the Gini gain stands next to the entropy gain.</p></div>
  <div class="dt-live-grid">
    <div><svg id="giniPlane" viewBox="0 0 520 450" role="img" aria-label="Students on the plane and the current threshold"></svg></div>
    <div class="dt-controls">
      <div class="dt-seg"><button type="button" data-gf="0" aria-pressed="true">hours</button><button type="button" data-gf="1" aria-pressed="false">absences</button></div>
      <div class="dt-control"><label for="giniR"><span>threshold</span><output id="giniT">—</output></label>
        <input id="giniR" type="range" min="0" max="8" step="1" value="5"></div>
      <div class="dt-metrics">
        <div class="dt-metric"><span>Gini of the root</span><strong>0.500</strong></div>
        <div class="dt-metric"><span>weighted Gini of children</span><strong id="giniW">—</strong></div>
        <div class="dt-metric is-main"><span>Gini gain ΔG</span><strong id="giniG">—</strong></div>
        <div class="dt-metric"><span>entropy gain IG</span><strong id="giniIG">—</strong></div>
        <div class="dt-metric"><span>rank among 16 thresholds</span><strong id="giniRank">—</strong></div>
      </div>
    </div>
  </div>
  <div class="dt-groups">
    <div class="dt-group"><svg id="giniSqL" viewBox="0 0 420 240" role="img" aria-label="Square of pairs for the left group"></svg><div class="dt-formula" id="giniFL"></div></div>
    <div class="dt-group"><svg id="giniSqR" viewBox="0 0 420 240" role="img" aria-label="Square of pairs for the right group"></svg><div class="dt-formula" id="giniFR"></div></div>
  </div>
  <div class="dt-formula" id="giniFW"></div>
  <div class="dt-bars"><svg id="giniBars" viewBox="0 0 900 220" role="img" aria-label="Gini gain and entropy gain for all 16 thresholds"></svg></div>
</div>
<script>
(function () {
  var svg = document.getElementById('giniPlane');
  if (!svg) return;
  function el(n, a, t) {
    var e = document.createElementNS('http://www.w3.org/2000/svg', n);
    for (var k in a) e.setAttribute(k, a[k]);
    if (t !== undefined) e.textContent = t;
    return e;
  }
  function fmt(v, d) { return v.toFixed(d).replace('.', '.'); }
  function H(k, n) {
    if (n === 0) return 0;
    var p = k / n, s = 0;
    [p, 1 - p].forEach(function (q) { if (q > 0) s -= q * Math.log2(q); });
    return s;
  }
  function tex(node, src, plain) {
    if (window.katex) window.katex.render(src, node, {throwOnError: false, displayMode: false});
    else node.textContent = plain;
  }
  function G(k, n) { if (n === 0) return 0; var p = k / n; return 1 - p * p - (1 - p) * (1 - p); }
  var D = [[2, 3, 0], [4, 7, 0], [6, 4, 0], [8, 1, 1], [10, 8, 0], [12, 5, 0], [14, 2, 1], [16, 6, 1], [18, 3, 1], [20, 4, 1]];
  var NAMES = ['hours', 'absences'];
  var cands = [];
  [0, 1].forEach(function (f) {
    var vals = Array.from(new Set(D.map(function (r) { return r[f]; }))).sort(function (a, b) { return a - b; });
    for (var i = 0; i + 1 < vals.length; i++) {
      var t = (vals[i] + vals[i + 1]) / 2;
      var L = D.filter(function (r) { return r[f] <= t; }), R = D.filter(function (r) { return r[f] > t; });
      var kL = L.filter(function (r) { return r[2]; }).length, kR = R.filter(function (r) { return r[2]; }).length;
      var gL = G(kL, L.length), gR = G(kR, R.length), w = (L.length * gL + R.length * gR) / D.length;
      var ig = 1 - (L.length * H(kL, L.length) + R.length * H(kR, R.length)) / D.length;
      cands.push({f: f, t: t, nL: L.length, kL: kL, nR: R.length, kR: kR, gL: gL, gR: gR, w: w, g: 0.5 - w, ig: ig});
    }
  });
  var sorted = cands.slice().sort(function (a, b) { return b.g - a.g; });
  function rank(c) { return sorted.filter(function (q) { return q.g > c.g + 1e-9; }).length + 1; }
  var best = sorted[0];
  var st = {f: 0, i: 5};
  var P = {x0: 60, y0: 390, kx: 20, ky: 32};
  function X(h) { return P.x0 + h * P.kx; }
  function Y(a) { return P.y0 - a * P.ky; }
  function num(v) { return String(v).replace('.', '.'); }
  function list() { return cands.filter(function (c) { return c.f === st.f; }); }
  function clear(s, w, h) { while (s.firstChild) s.removeChild(s.firstChild); s.appendChild(el('rect', {x: 0, y: 0, width: w, height: h, fill: '#FFFFFF'})); }
  function drawPlane(c) {
    clear(svg, 520, 450);
    var W = 22 * P.kx, Hh = 10 * P.ky;
    var tint = function (k, n) { return k === n ? '#EEF6E2' : (k === 0 ? '#FCE9E9' : '#F7F4EC'); };
    svg.appendChild(el('rect', {x: P.x0, y: Y(10), width: W, height: Hh, fill: '#FFFFFF', stroke: '#D8D4C8'}));
    if (c.f === 0) {
      svg.appendChild(el('rect', {x: P.x0, y: Y(10), width: X(c.t) - P.x0, height: Hh, fill: tint(c.kL, c.nL)}));
      svg.appendChild(el('rect', {x: X(c.t), y: Y(10), width: X(22) - X(c.t), height: Hh, fill: tint(c.kR, c.nR)}));
      svg.appendChild(el('line', {x1: X(c.t), y1: Y(10), x2: X(c.t), y2: P.y0, stroke: '#C29E08', 'stroke-width': 3}));
      svg.appendChild(el('text', {x: X(c.t), y: Y(10) - 8, 'text-anchor': 'middle', 'font-size': 13, 'font-weight': 700, fill: '#8F7406'}, 'hours = ' + num(c.t)));
    } else {
      svg.appendChild(el('rect', {x: P.x0, y: Y(c.t), width: W, height: P.y0 - Y(c.t), fill: tint(c.kL, c.nL)}));
      svg.appendChild(el('rect', {x: P.x0, y: Y(10), width: W, height: Y(c.t) - Y(10), fill: tint(c.kR, c.nR)}));
      svg.appendChild(el('line', {x1: P.x0, y1: Y(c.t), x2: X(22), y2: Y(c.t), stroke: '#C29E08', 'stroke-width': 3}));
      svg.appendChild(el('text', {x: X(22) - 6, y: Y(c.t) - 7, 'text-anchor': 'end', 'font-size': 13, 'font-weight': 700, fill: '#8F7406'}, 'absences = ' + num(c.t)));
    }
    for (var h = 0; h <= 20; h += 4) svg.appendChild(el('text', {x: X(h), y: P.y0 + 20, 'text-anchor': 'middle', 'font-size': 13, fill: '#5E5850'}, String(h)));
    for (var a = 0; a <= 10; a += 2) svg.appendChild(el('text', {x: P.x0 - 9, y: Y(a) + 5, 'text-anchor': 'end', 'font-size': 13, fill: '#5E5850'}, String(a)));
    svg.appendChild(el('text', {x: X(11), y: P.y0 + 42, 'text-anchor': 'middle', 'font-size': 14, fill: '#5E5850'}, 'study hours'));
    svg.appendChild(el('text', {x: 22, y: Y(5), 'text-anchor': 'middle', 'font-size': 14, fill: '#5E5850', transform: 'rotate(-90 22 ' + Y(5) + ')'}, 'absences'));
    D.forEach(function (r, i) {
      svg.appendChild(el('circle', {cx: X(r[0]), cy: Y(r[1]), r: 11.5, fill: r[2] ? '#73B222' : '#C30B0A', stroke: '#FFFFFF', 'stroke-width': 1.5}));
      svg.appendChild(el('text', {x: X(r[0]), y: Y(r[1]) + 4.5, 'text-anchor': 'middle', 'font-size': 12, 'font-weight': 700, fill: '#FFFFFF'}, String(i + 1)));
    });
  }
  function drawSquare(s, title, k, n) {
    clear(s, 420, 240);
    var p = k / n, S = 160, x0 = 26, y0 = 60;
    s.appendChild(el('text', {x: 6, y: 20, 'font-size': 17, 'font-weight': 700, fill: '#111111'}, title + ': ' + n + ' in total, passed: ' + k));
    var step = Math.min(14, 300 / n);
    for (var i = 0; i < n; i++) s.appendChild(el('circle', {cx: 16 + i * step + 5, cy: 38, r: Math.min(5.5, step / 2 - 0.5), fill: i < k ? '#73B222' : '#C30B0A'}));
    var a = p * S;
    var cells = [[0, 0, a, a, '#CFE6B0'], [a, a, S - a, S - a, '#F5C4C4'], [a, 0, S - a, a, '#F1DE8E'], [0, a, a, S - a, '#F1DE8E']];
    cells.forEach(function (q) { if (q[2] > 0 && q[3] > 0) s.appendChild(el('rect', {x: x0 + q[0], y: y0 + q[1], width: q[2], height: q[3], fill: q[4], stroke: '#FFFFFF', 'stroke-width': 1.5})); });
    s.appendChild(el('rect', {x: x0, y: y0, width: S, height: S, fill: 'none', stroke: '#A8A296'}));
    if (a > 14) s.appendChild(el('text', {x: x0 + a / 2, y: y0 - 4, 'text-anchor': 'middle', 'font-size': 13, fill: '#5F9420'}, 'pass'));
    if (S - a > 14) s.appendChild(el('text', {x: x0 + a + (S - a) / 2, y: y0 - 4, 'text-anchor': 'middle', 'font-size': 13, fill: '#9C0908'}, 'fail'));
    s.appendChild(el('text', {x: x0 + S / 2, y: y0 + S + 18, 'text-anchor': 'middle', 'font-size': 13, fill: '#5E5850'}, 'first student'));
    s.appendChild(el('text', {x: x0 - 10, y: y0 + S / 2, 'text-anchor': 'middle', 'font-size': 13, fill: '#5E5850', transform: 'rotate(-90 ' + (x0 - 10) + ' ' + (y0 + S / 2) + ')'}, 'second student'));
    var lx = 208, rows = [
      ['#CFE6B0', 'both passed', 'p²', p * p],
      ['#F5C4C4', 'both failed', '(1−p)²', (1 - p) * (1 - p)],
      ['#F1DE8E', 'different outcomes', '2p(1−p) = G', 2 * p * (1 - p)]];
    rows.forEach(function (r, j) {
      var y = 82 + j * 50;
      s.appendChild(el('rect', {x: lx, y: y - 14, width: 18, height: 18, fill: r[0], stroke: '#A8A296'}));
      s.appendChild(el('text', {x: lx + 26, y: y, 'font-size': 15, fill: '#111111', 'font-weight': j === 2 ? 700 : 400}, r[1]));
      s.appendChild(el('text', {x: lx + 26, y: y + 20, 'font-size': 15, fill: j === 2 ? '#8F7406' : '#5E5850', 'font-weight': j === 2 ? 700 : 400}, r[2] + ' = ' + fmt(r[3], 3)));
    });
  }
  function gtex(name, k, n) {
    var f = function (a) { return '\\left(\\tfrac{' + a + '}{' + n + '}\\right)^2'; };
    if (k === 0 || k === n) return name + ' = 1 - ' + f(k) + ' - ' + f(n - k) + ' = 0';
    return name + ' = 1 - ' + f(k) + ' - ' + f(n - k) + ' = \\tfrac{' + (2 * k * (n - k)) + '}{' + (n * n) + '} \\approx ' + fmt(G(k, n), 3).replace(',', '.');
  }
  var bars = document.getElementById('giniBars');
  function drawBars(c) {
    clear(bars, 900, 220);
    var base = 165, k = 200;
    bars.appendChild(el('line', {x1: 30, y1: base, x2: 890, y2: base, stroke: '#D8D4C8'}));
    bars.appendChild(el('rect', {x: 30, y: 8, width: 12, height: 12, fill: '#C29E08'}));
    bars.appendChild(el('text', {x: 48, y: 19, 'font-size': 13, fill: '#5E5850'}, 'Gini gain'));
    bars.appendChild(el('rect', {x: 170, y: 8, width: 12, height: 12, fill: '#3576C0'}));
    bars.appendChild(el('text', {x: 188, y: 19, 'font-size': 13, fill: '#5E5850'}, 'entropy gain (for comparison, same scale)'));
    cands.forEach(function (q, j) {
      var x = q.f === 0 ? 50 + j * 50 : 50 + 9 * 50 + 40 + (j - 9) * 50;
      var on = q === c;
      [[q.g, on ? '#C29E08' : '#E6D9A4', 0], [q.ig, on ? '#3576C0' : '#BFD2EA', 17]].forEach(function (b) {
        var r = el('rect', {x: x + b[2], y: base - b[0] * k - 1, width: 16, height: b[0] * k + 1, rx: 2, 'class': 'bar', fill: b[1]});
        r.addEventListener('click', function () { st.f = q.f; st.i = list().indexOf(q); sync(); });
        bars.appendChild(r);
      });
      if (on) {
        bars.appendChild(el('text', {x: x + 15, y: base - q.g * k - 6, 'text-anchor': 'end', 'font-size': 11, 'font-weight': 700, fill: '#8F7406'}, fmt(q.g, 3)));
        bars.appendChild(el('text', {x: x + 18, y: base - q.ig * k - 6, 'text-anchor': 'start', 'font-size': 11, 'font-weight': 700, fill: '#2A5E9B'}, fmt(q.ig, 3)));
      }
      bars.appendChild(el('text', {x: x + 17, y: base + 16, 'text-anchor': 'middle', 'font-size': 12, fill: on ? '#111111' : '#5E5850', 'font-weight': on ? 700 : 400}, num(q.t)));
    });
    bars.appendChild(el('text', {x: 50 + 4 * 50 + 17, y: base + 38, 'text-anchor': 'middle', 'font-size': 13, 'font-weight': 700, fill: '#5E5850'}, 'hours thresholds'));
    bars.appendChild(el('text', {x: 540 + 3 * 50 + 17, y: base + 38, 'text-anchor': 'middle', 'font-size': 13, 'font-weight': 700, fill: '#5E5850'}, 'absences thresholds'));
  }
  function sync() {
    var L = list(), range = document.getElementById('giniR');
    range.max = L.length - 1;
    st.i = Math.max(0, Math.min(L.length - 1, st.i));
    range.value = st.i;
    document.querySelectorAll('#giniLive [data-gf]').forEach(function (b) { b.setAttribute('aria-pressed', String(+b.getAttribute('data-gf') === st.f)); });
    var c = L[st.i];
    document.getElementById('giniT').textContent = NAMES[c.f] + ' ≤ ' + num(c.t);
    document.getElementById('giniW').textContent = fmt(c.w, 3);
    document.getElementById('giniG').textContent = fmt(c.g, 3) + (c === best ? '  ★ best' : '');
    document.getElementById('giniIG').textContent = fmt(c.ig, 3);
    document.getElementById('giniRank').textContent = rank(c) + '​';
    drawPlane(c);
    drawSquare(document.getElementById('giniSqL'), 'left (≤)', c.kL, c.nL);
    drawSquare(document.getElementById('giniSqR'), 'right (>)', c.kR, c.nR);
    tex(document.getElementById('giniFL'), gtex('G_L', c.kL, c.nL), 'G_L = ' + fmt(c.gL, 3));
    tex(document.getElementById('giniFR'), gtex('G_R', c.kR, c.nR), 'G_R = ' + fmt(c.gR, 3));
    var src = '\\Delta G = 0.5 - \\tfrac{' + c.nL + '}{10}\\cdot ' + fmt(c.gL, 3).replace(',', '.') + ' - \\tfrac{' + c.nR + '}{10}\\cdot '
            + fmt(c.gR, 3).replace(',', '.') + ' = ' + fmt(c.g, 3).replace(',', '.');
    tex(document.getElementById('giniFW'), src, 'ΔG = ' + fmt(c.g, 3));
    drawBars(c);
  }
  document.getElementById('giniR').addEventListener('input', function (ev) { st.i = +ev.target.value; sync(); });
  document.querySelectorAll('#giniLive [data-gf]').forEach(function (b) {
    b.addEventListener('click', function () { var f = +b.getAttribute('data-gf'); if (f !== st.f) { st.f = f; st.i = 0; } sync(); });
  });
  sync();
})();
</script>

<p>
  The yellow bars are about half as tall as the blue ones, but they rise and fall together: the rank of each threshold by Gini is the same as its rank by entropy, ties included. For example, “hours ≤ 7” and “hours ≤ 15” share second place in both rankings. This follows directly from the fact that the curve <span class="math-inline" data-tex="2G(p)"></span> almost repeats <span class="math-inline" data-tex="H(p)"></span>, as in the last step of the diagram above.
</p>

<p>
  In practice the choice of measure rarely changes the quality noticeably. Gini is slightly faster because it uses squares instead of a logarithm. Entropy penalizes nodes with a small share of one of the classes more strongly (the sides of the curve are steeper), so it is sometimes preferred on imbalanced data.
</p>

## Part 7. Overfitting: the tree memorizes noise

<p>
  Without limits, a tree grows until all leaves are pure. On our ten students this took two questions. Let us see what happens when the data contains a student whose result the features do not explain.
</p>

<div class="stage" id="stageOverfit" tabindex="0">
  <div class="stage-figure">
<svg id="dtOverfit" viewBox="0 0 960 500" role="img" aria-label="Overfitting: the full tree cuts out a corner for one student, a tree of depth 2 ignores that student"><style>#dtOverfit { font-family: Helvetica, Arial, sans-serif; }</style>
<text x="70" y="30" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">students on the plane</text>
<text x="515" y="30" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">tree</text>
<g data-key="ax"><rect x="70" y="60" width="418" height="360" rx="0" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><line x1="70" y1="420" x2="70" y2="425" stroke="#5E5850" stroke-width="1"/><text x="70" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">0</text><line x1="146" y1="420" x2="146" y2="425" stroke="#5E5850" stroke-width="1"/><text x="146" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">4</text><line x1="222" y1="420" x2="222" y2="425" stroke="#5E5850" stroke-width="1"/><text x="222" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">8</text><line x1="298" y1="420" x2="298" y2="425" stroke="#5E5850" stroke-width="1"/><text x="298" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">12</text><line x1="374" y1="420" x2="374" y2="425" stroke="#5E5850" stroke-width="1"/><text x="374" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">16</text><line x1="450" y1="420" x2="450" y2="425" stroke="#5E5850" stroke-width="1"/><text x="450" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">20</text><line x1="65" y1="420" x2="70" y2="420" stroke="#5E5850" stroke-width="1"/><text x="61" y="425" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">0</text><line x1="65" y1="348" x2="70" y2="348" stroke="#5E5850" stroke-width="1"/><text x="61" y="353" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">2</text><line x1="65" y1="276" x2="70" y2="276" stroke="#5E5850" stroke-width="1"/><text x="61" y="281" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">4</text><line x1="65" y1="204" x2="70" y2="204" stroke="#5E5850" stroke-width="1"/><text x="61" y="209" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">6</text><line x1="65" y1="132" x2="70" y2="132" stroke="#5E5850" stroke-width="1"/><text x="61" y="137" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">8</text><line x1="65" y1="60" x2="70" y2="60" stroke="#5E5850" stroke-width="1"/><text x="61" y="65" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">10</text><text x="279" y="464" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">study hours</text><text x="36" y="240" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400" transform="rotate(-90 36 240)">absences</text></g>
<g data-key="reg0" data-only="1"><rect x="70" y="348" width="247" height="72" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><rect x="70" y="60" width="247" height="288" rx="0" fill="#FCE9E9" stroke="none" stroke-width="0"/><line x1="70" y1="348" x2="317" y2="348" stroke="#C29E08" stroke-width="2.2"/><rect x="317" y="60" width="171" height="360" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><line x1="317" y1="60" x2="317" y2="420" stroke="#C29E08" stroke-width="2.2"/></g>
<g data-key="regF" data-only="1"><rect x="70" y="348" width="247" height="72" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><rect x="70" y="150" width="247" height="198" rx="0" fill="#FCE9E9" stroke="none" stroke-width="0"/><rect x="70" y="60" width="142.5" height="90" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><rect x="212.5" y="60" width="104.5" height="90" rx="0" fill="#FCE9E9" stroke="none" stroke-width="0"/><line x1="212.5" y1="60" x2="212.5" y2="150" stroke="#C29E08" stroke-width="2.2"/><line x1="70" y1="150" x2="317" y2="150" stroke="#C29E08" stroke-width="2.2"/><line x1="70" y1="348" x2="317" y2="348" stroke="#C29E08" stroke-width="2.2"/><rect x="317" y="60" width="171" height="360" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><line x1="317" y1="60" x2="317" y2="420" stroke="#C29E08" stroke-width="2.2"/></g>
<g data-key="regM" data-only="1"><rect x="70" y="348" width="247" height="72" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><rect x="70" y="60" width="247" height="288" rx="0" fill="#FCE9E9" stroke="none" stroke-width="0"/><line x1="70" y1="348" x2="317" y2="348" stroke="#C29E08" stroke-width="2.2"/><rect x="317" y="60" width="171" height="360" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><line x1="317" y1="60" x2="317" y2="420" stroke="#C29E08" stroke-width="2.2"/></g>
<g data-key="box" data-only="1"><rect x="70" y="60" width="142.5" height="90" rx="0" fill="none" stroke="#3576C0" stroke-width="2.6"/><text x="218.5" y="78" font-size="12" fill="#2A5E9B" text-anchor="start" font-weight="700">a leaf with one</text><text x="218.5" y="94" font-size="12" fill="#2A5E9B" text-anchor="start" font-weight="700">student</text></g>
<g data-key="pts"><circle cx="108" cy="312" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="108" y="316.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="146" cy="168" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="146" y="172.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="184" cy="276" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="184" y="280.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><circle cx="222" cy="384" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="222" y="388.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">4</text><circle cx="260" cy="132" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="260" y="136.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">5</text><circle cx="298" cy="240" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="298" y="244.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">6</text><circle cx="336" cy="348" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="336" y="352.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">7</text><circle cx="374" cy="204" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="374" y="208.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">8</text><circle cx="412" cy="312" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="412" y="316.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">9</text><circle cx="450" cy="276" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="450" y="280.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">10</text></g>
<g data-key="s11" data-only="1"><circle cx="165" cy="132" r="12.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="165" y="136.5" font-size="11" fill="#FFFFFF" text-anchor="middle" font-weight="700">11</text><text x="183" y="162" font-size="12" fill="#5F9420" text-anchor="start" font-weight="700">student 11</text></g>
<g data-key="r11" data-only="1"><circle cx="165" cy="132" r="19" fill="none" stroke="#3576C0" stroke-width="2.2" stroke-dasharray="4 3"/></g>
<g data-key="test" data-only="1"><rect x="117" y="86" width="20" height="20" rx="3" fill="#C30B0A" stroke="#3576C0" stroke-width="2.4"/><rect x="193" y="86" width="20" height="20" rx="3" fill="#C30B0A" stroke="#3576C0" stroke-width="2.4"/><rect x="250" y="374" width="20" height="20" rx="3" fill="#73B222" stroke="#3576C0" stroke-width="2.4"/><rect x="383" y="266" width="20" height="20" rx="3" fill="#73B222" stroke="#3576C0" stroke-width="2.4"/><rect x="269" y="266" width="20" height="20" rx="3" fill="#C30B0A" stroke="#3576C0" stroke-width="2.4"/><rect x="402" y="158" width="20" height="20" rx="3" fill="#73B222" stroke="#3576C0" stroke-width="2.4"/></g>
<g data-key="errF" data-only="1"><circle cx="127" cy="96" r="17" fill="none" stroke="#C30B0A" stroke-width="2.2" stroke-dasharray="4 3"/><circle cx="203" cy="96" r="17" fill="none" stroke="#C30B0A" stroke-width="2.2" stroke-dasharray="4 3"/></g>
<g data-key="errM" data-only="1"><circle cx="165" cy="132" r="19" fill="none" stroke="#C30B0A" stroke-width="2.2" stroke-dasharray="4 3"/></g>
<g data-key="tO" data-only="1"><line x1="771.67" y1="107" x2="661.67" y2="183" stroke="#A8A296" stroke-width="1.6"/><text x="700.67" y="149" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">yes</text><line x1="661.67" y1="237" x2="588.33" y2="313" stroke="#A8A296" stroke-width="1.6"/><text x="609" y="279" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">yes</text><line x1="661.67" y1="237" x2="735" y2="313" stroke="#A8A296" stroke-width="1.6"/><text x="714.33" y="279" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">no</text><line x1="771.67" y1="107" x2="881.67" y2="183" stroke="#A8A296" stroke-width="1.6"/><text x="842.67" y="149" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">no</text><rect x="543.33" y="313" width="90" height="54" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="588.33" y="334" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">pass</text><circle cx="588.33" cy="354" r="5" fill="#73B222"/><rect x="690" y="313" width="90" height="54" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="735" y="334" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">fail</text><circle cx="709" cy="354" r="5" fill="#C30B0A"/><circle cx="722" cy="354" r="5" fill="#C30B0A"/><circle cx="735" cy="354" r="5" fill="#C30B0A"/><circle cx="748" cy="354" r="5" fill="#C30B0A"/><circle cx="761" cy="354" r="5" fill="#C30B0A"/><rect x="586.67" y="183" width="150" height="54" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="661.67" y="204" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">absences ≤ 2</text><circle cx="629.17" cy="224" r="5" fill="#73B222"/><circle cx="642.17" cy="224" r="5" fill="#C30B0A"/><circle cx="655.17" cy="224" r="5" fill="#C30B0A"/><circle cx="668.17" cy="224" r="5" fill="#C30B0A"/><circle cx="681.17" cy="224" r="5" fill="#C30B0A"/><circle cx="694.17" cy="224" r="5" fill="#C30B0A"/><rect x="836.67" y="183" width="90" height="54" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="881.67" y="204" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">pass</text><circle cx="862.17" cy="224" r="5" fill="#73B222"/><circle cx="875.17" cy="224" r="5" fill="#73B222"/><circle cx="888.17" cy="224" r="5" fill="#73B222"/><circle cx="901.17" cy="224" r="5" fill="#73B222"/><rect x="696.67" y="53" width="150" height="54" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="771.67" y="74" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">hours ≤ 13</text><circle cx="713.17" cy="94" r="5" fill="#73B222"/><circle cx="726.17" cy="94" r="5" fill="#73B222"/><circle cx="739.17" cy="94" r="5" fill="#73B222"/><circle cx="752.17" cy="94" r="5" fill="#73B222"/><circle cx="765.17" cy="94" r="5" fill="#73B222"/><circle cx="778.17" cy="94" r="5" fill="#C30B0A"/><circle cx="791.17" cy="94" r="5" fill="#C30B0A"/><circle cx="804.17" cy="94" r="5" fill="#C30B0A"/><circle cx="817.17" cy="94" r="5" fill="#C30B0A"/><circle cx="830.17" cy="94" r="5" fill="#C30B0A"/></g>
<g data-key="tF" data-only="1"><line x1="773.5" y1="97" x2="636" y2="137" stroke="#A8A296" stroke-width="1.6"/><text x="688.75" y="121" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">yes</text><line x1="636" y1="187" x2="559" y2="227" stroke="#A8A296" stroke-width="1.6"/><text x="581.5" y="211" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">yes</text><line x1="636" y1="187" x2="713" y2="227" stroke="#A8A296" stroke-width="1.6"/><text x="690.5" y="211" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">no</text><line x1="713" y1="277" x2="647" y2="317" stroke="#A8A296" stroke-width="1.6"/><text x="664" y="301" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">yes</text><line x1="713" y1="277" x2="779" y2="317" stroke="#A8A296" stroke-width="1.6"/><text x="762" y="301" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">no</text><line x1="779" y1="367" x2="735" y2="407" stroke="#A8A296" stroke-width="1.6"/><text x="741" y="391" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">yes</text><line x1="779" y1="367" x2="823" y2="407" stroke="#A8A296" stroke-width="1.6"/><text x="817" y="391" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">no</text><line x1="773.5" y1="97" x2="911" y2="137" stroke="#A8A296" stroke-width="1.6"/><text x="858.25" y="121" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">no</text><rect x="519" y="227" width="80" height="50" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="559" y="246" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">pass</text><circle cx="559" cy="266" r="5" fill="#73B222"/><rect x="607" y="317" width="80" height="50" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="647" y="336" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">fail</text><circle cx="627.5" cy="356" r="5" fill="#C30B0A"/><circle cx="640.5" cy="356" r="5" fill="#C30B0A"/><circle cx="653.5" cy="356" r="5" fill="#C30B0A"/><circle cx="666.5" cy="356" r="5" fill="#C30B0A"/><rect x="695" y="407" width="80" height="50" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="735" y="426" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">pass</text><circle cx="735" cy="446" r="5" fill="#73B222"/><rect x="783" y="407" width="80" height="50" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="823" y="426" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">fail</text><circle cx="823" cy="446" r="5" fill="#C30B0A"/><rect x="717" y="317" width="124" height="50" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="779" y="336" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">hours ≤ 7.5</text><circle cx="772.5" cy="356" r="5" fill="#73B222"/><circle cx="785.5" cy="356" r="5" fill="#C30B0A"/><rect x="651" y="227" width="124" height="50" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="713" y="246" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">absences ≤ 7.5</text><circle cx="680.5" cy="266" r="5" fill="#73B222"/><circle cx="693.5" cy="266" r="5" fill="#C30B0A"/><circle cx="706.5" cy="266" r="5" fill="#C30B0A"/><circle cx="719.5" cy="266" r="5" fill="#C30B0A"/><circle cx="732.5" cy="266" r="5" fill="#C30B0A"/><circle cx="745.5" cy="266" r="5" fill="#C30B0A"/><rect x="574" y="137" width="124" height="50" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="636" y="156" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">absences ≤ 2</text><circle cx="597" cy="176" r="5" fill="#73B222"/><circle cx="610" cy="176" r="5" fill="#73B222"/><circle cx="623" cy="176" r="5" fill="#C30B0A"/><circle cx="636" cy="176" r="5" fill="#C30B0A"/><circle cx="649" cy="176" r="5" fill="#C30B0A"/><circle cx="662" cy="176" r="5" fill="#C30B0A"/><circle cx="675" cy="176" r="5" fill="#C30B0A"/><rect x="871" y="137" width="80" height="50" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="911" y="156" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">pass</text><circle cx="891.5" cy="176" r="5" fill="#73B222"/><circle cx="904.5" cy="176" r="5" fill="#73B222"/><circle cx="917.5" cy="176" r="5" fill="#73B222"/><circle cx="930.5" cy="176" r="5" fill="#73B222"/><rect x="698.5" y="47" width="150" height="50" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="773.5" y="66" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">hours ≤ 13</text><circle cx="708.5" cy="86" r="5" fill="#73B222"/><circle cx="721.5" cy="86" r="5" fill="#73B222"/><circle cx="734.5" cy="86" r="5" fill="#73B222"/><circle cx="747.5" cy="86" r="5" fill="#73B222"/><circle cx="760.5" cy="86" r="5" fill="#73B222"/><circle cx="773.5" cy="86" r="5" fill="#73B222"/><circle cx="786.5" cy="86" r="5" fill="#C30B0A"/><circle cx="799.5" cy="86" r="5" fill="#C30B0A"/><circle cx="812.5" cy="86" r="5" fill="#C30B0A"/><circle cx="825.5" cy="86" r="5" fill="#C30B0A"/><circle cx="838.5" cy="86" r="5" fill="#C30B0A"/></g>
<g data-key="tM" data-only="1"><line x1="771.67" y1="107" x2="661.67" y2="183" stroke="#A8A296" stroke-width="1.6"/><text x="700.67" y="149" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">yes</text><line x1="661.67" y1="237" x2="588.33" y2="313" stroke="#A8A296" stroke-width="1.6"/><text x="609" y="279" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">yes</text><line x1="661.67" y1="237" x2="735" y2="313" stroke="#A8A296" stroke-width="1.6"/><text x="714.33" y="279" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">no</text><line x1="771.67" y1="107" x2="881.67" y2="183" stroke="#A8A296" stroke-width="1.6"/><text x="842.67" y="149" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">no</text><rect x="543.33" y="313" width="90" height="54" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="588.33" y="334" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">pass</text><circle cx="588.33" cy="354" r="5" fill="#73B222"/><rect x="688" y="313" width="94" height="54" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="735" y="334" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">fail</text><circle cx="702.5" cy="354" r="5" fill="#73B222"/><circle cx="715.5" cy="354" r="5" fill="#C30B0A"/><circle cx="728.5" cy="354" r="5" fill="#C30B0A"/><circle cx="741.5" cy="354" r="5" fill="#C30B0A"/><circle cx="754.5" cy="354" r="5" fill="#C30B0A"/><circle cx="767.5" cy="354" r="5" fill="#C30B0A"/><rect x="586.67" y="183" width="150" height="54" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="661.67" y="204" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">absences ≤ 2</text><circle cx="622.67" cy="224" r="5" fill="#73B222"/><circle cx="635.67" cy="224" r="5" fill="#73B222"/><circle cx="648.67" cy="224" r="5" fill="#C30B0A"/><circle cx="661.67" cy="224" r="5" fill="#C30B0A"/><circle cx="674.67" cy="224" r="5" fill="#C30B0A"/><circle cx="687.67" cy="224" r="5" fill="#C30B0A"/><circle cx="700.67" cy="224" r="5" fill="#C30B0A"/><rect x="836.67" y="183" width="90" height="54" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="881.67" y="204" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">pass</text><circle cx="862.17" cy="224" r="5" fill="#73B222"/><circle cx="875.17" cy="224" r="5" fill="#73B222"/><circle cx="888.17" cy="224" r="5" fill="#73B222"/><circle cx="901.17" cy="224" r="5" fill="#73B222"/><rect x="696.67" y="53" width="150" height="54" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="771.67" y="74" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">hours ≤ 13</text><circle cx="706.67" cy="94" r="5" fill="#73B222"/><circle cx="719.67" cy="94" r="5" fill="#73B222"/><circle cx="732.67" cy="94" r="5" fill="#73B222"/><circle cx="745.67" cy="94" r="5" fill="#73B222"/><circle cx="758.67" cy="94" r="5" fill="#73B222"/><circle cx="771.67" cy="94" r="5" fill="#73B222"/><circle cx="784.67" cy="94" r="5" fill="#C30B0A"/><circle cx="797.67" cy="94" r="5" fill="#C30B0A"/><circle cx="810.67" cy="94" r="5" fill="#C30B0A"/><circle cx="823.67" cy="94" r="5" fill="#C30B0A"/><circle cx="836.67" cy="94" r="5" fill="#C30B0A"/></g>
<g data-key="sF0" data-only="1"><text x="955" y="30" font-size="13" fill="#5F9420" text-anchor="end" font-weight="700">correct on training: 11 of 11</text></g>
<g data-key="sF" data-only="1"><text x="955" y="30" font-size="13" fill="#9C0908" text-anchor="end" font-weight="700">training: 11 of 11 · new: 4 of 6</text></g>
<g data-key="sM" data-only="1"><text x="955" y="30" font-size="13" fill="#5F9420" text-anchor="end" font-weight="700">training: 10 of 11 · new: 6 of 6</text></g>
<text x="40" y="490" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">circles: training students · squares: new students, the color shows their true outcome</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="ax reg0 pts s11 r11 tO" data-focus="s11 r11">
      <div class="step-kicker">Step 1 · a new student in the data</div>
      <h4>Student 11: 5 hours, 8 absences, passed</h4>
      <p>Let us add an eleventh student to the training data. This student studied little and missed almost all the classes, but passed the exam. Such cases happen: a lucky exam question, cheating, an examiner in a good mood. The features do not explain this, so for the model it is noise.</p>
<p>The old tree would have answered “will fail” about this student: the point lies in the red zone. Let us train the tree again on all 11 students.</p>
    </div>
    <div class="step-panel" data-on="ax regF pts s11 tF box sF0" data-focus="tF box">
      <div class="step-kicker">Step 2 · the full tree</div>
      <h4>The tree cut out a corner for one student</h4>
      <p>Without limits the tree grows until all leaves are pure. The first two questions are the same as before. Then the upper left node, where student 11 was alone among five students who failed, is split two more times: “absences ≤ 7.5”, then “hours ≤ 7.5”.</p>
<p>The result has depth 4 and five leaves. The blue frame shows the leaf that contains only student 11: by this leaf, any student with at most 7.5 hours and more than 7.5 absences will get the answer “will pass”. There are no mistakes on the training data, 11 of 11.</p>
    </div>
    <div class="step-panel" data-on="ax regF pts s11 tF box test errF sF" data-focus="test errF sF">
      <div class="step-kicker">Step 3 · checking on new students</div>
      <h4>On new students the corner causes two mistakes</h4>
      <p>Let us take six new students who were not in the training data; the squares are colored by their true outcome. Two of them studied for 3 and 7 hours, missed 9 classes each and failed. Both landed in the cut-out corner, and the tree answered “will pass” for them.</p>
<p>The result: 11 of 11 on training, 4 of 6 on new students. The tree memorized an accident of one student and applies it to everyone who happens to be nearby. This is called overfitting.</p>
    </div>
    <div class="step-panel" data-on="ax regM pts s11 tM test errM sM" data-focus="tM errM sM">
      <div class="step-kicker">Step 4 · depth 2</div>
      <h4>Limiting the depth removes the corner</h4>
      <p>Let us train the tree with <code>max_depth=2</code>. After two questions growth stops, and the upper left leaf stays mixed: it has 6 students, 1 passed. The majority answer of the leaf is “failed”, and the share 1/6 shows that exceptions do occur in this leaf.</p>
<p>Student 11 is now classified incorrectly, so it is 10 of 11 on training. But on new students it is 6 of 6. A small training error here means that the model did not bend its answers to fit one random point.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p>
  The training error of a full tree is always zero unless there are two objects with the same features and different labels. So it cannot be used to judge the quality of the tree: that has to be judged on data the tree has not seen. The six new students in the diagram above are exactly such a held-out set.
</p>

<p>
  Tree growth is limited with hyperparameters. The most common ones in <code>sklearn</code>:
</p>

<ul>
  <li><code>max_depth</code>: the largest number of questions from the root to a leaf;</li>
  <li><code>min_samples_leaf</code>: how many objects must remain in each leaf; with the value 2, a leaf holding only student 11 is forbidden, but so is a leaf holding only student 4, and part 9 shows what comes of that;</li>
  <li><code>min_samples_split</code>: how many objects a node needs before it can be split at all;</li>
  <li><code>ccp_alpha</code>: pruning of a finished tree. A branch is kept only if it reduces the total impurity of the leaves by at least <code>ccp_alpha</code> per added leaf.</li>
</ul>

<p>
  The values are chosen by quality on a held-out set or by cross-validation: the tree is trained with different <code>max_depth</code> values, and the one with the smaller error on unseen data is taken.
</p>

## Part 8. Instability: one label changes the whole tree

<p>
  A single tree has a second weakness. The root question is chosen greedily, by the largest gain, and if two thresholds give similar gains, a small change in the data changes the winner. A different question at the root means different groups in all the branches below.
</p>

<div class="stage" id="stageUnstable" tabindex="0">
  <div class="stage-figure">
<svg id="dtUnstable" viewBox="0 0 960 500" role="img" aria-label="Tree instability: changing one label changes the root, three trees vote"><style>#dtUnstable { font-family: Helvetica, Arial, sans-serif; }</style>
<text x="70" y="30" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">students on the plane</text>
<text x="515" y="30" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">tree</text>
<g data-key="ax"><rect x="70" y="60" width="418" height="360" rx="0" fill="#FFFFFF" stroke="#D8D4C8" stroke-width="1.2"/><line x1="70" y1="420" x2="70" y2="425" stroke="#5E5850" stroke-width="1"/><text x="70" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">0</text><line x1="146" y1="420" x2="146" y2="425" stroke="#5E5850" stroke-width="1"/><text x="146" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">4</text><line x1="222" y1="420" x2="222" y2="425" stroke="#5E5850" stroke-width="1"/><text x="222" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">8</text><line x1="298" y1="420" x2="298" y2="425" stroke="#5E5850" stroke-width="1"/><text x="298" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">12</text><line x1="374" y1="420" x2="374" y2="425" stroke="#5E5850" stroke-width="1"/><text x="374" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">16</text><line x1="450" y1="420" x2="450" y2="425" stroke="#5E5850" stroke-width="1"/><text x="450" y="441" font-size="13" fill="#5E5850" text-anchor="middle" font-weight="400">20</text><line x1="65" y1="420" x2="70" y2="420" stroke="#5E5850" stroke-width="1"/><text x="61" y="425" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">0</text><line x1="65" y1="348" x2="70" y2="348" stroke="#5E5850" stroke-width="1"/><text x="61" y="353" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">2</text><line x1="65" y1="276" x2="70" y2="276" stroke="#5E5850" stroke-width="1"/><text x="61" y="281" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">4</text><line x1="65" y1="204" x2="70" y2="204" stroke="#5E5850" stroke-width="1"/><text x="61" y="209" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">6</text><line x1="65" y1="132" x2="70" y2="132" stroke="#5E5850" stroke-width="1"/><text x="61" y="137" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">8</text><line x1="65" y1="60" x2="70" y2="60" stroke="#5E5850" stroke-width="1"/><text x="61" y="65" font-size="13" fill="#5E5850" text-anchor="end" font-weight="400">10</text><text x="279" y="464" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400">study hours</text><text x="36" y="240" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="400" transform="rotate(-90 36 240)">absences</text></g>
<g data-key="reg0" data-only="1"><rect x="70" y="348" width="247" height="72" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><rect x="70" y="60" width="247" height="288" rx="0" fill="#FCE9E9" stroke="none" stroke-width="0"/><line x1="70" y1="348" x2="317" y2="348" stroke="#C29E08" stroke-width="2.2"/><rect x="317" y="60" width="171" height="360" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><line x1="317" y1="60" x2="317" y2="420" stroke="#C29E08" stroke-width="2.2"/></g>
<g data-key="regX" data-only="1"><rect x="70" y="258" width="133" height="162" rx="0" fill="#FCE9E9" stroke="none" stroke-width="0"/><rect x="203" y="258" width="285" height="162" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><line x1="203" y1="258" x2="203" y2="420" stroke="#C29E08" stroke-width="2.2"/><rect x="70" y="60" width="418" height="198" rx="0" fill="#FCE9E9" stroke="none" stroke-width="0"/><line x1="70" y1="258" x2="488" y2="258" stroke="#C29E08" stroke-width="2.2"/></g>
<g data-key="regN" data-only="1"><rect x="70" y="60" width="247" height="360" rx="0" fill="#FCE9E9" stroke="none" stroke-width="0"/><rect x="317" y="60" width="171" height="360" rx="0" fill="#EEF6E2" stroke="none" stroke-width="0"/><line x1="317" y1="60" x2="317" y2="420" stroke="#C29E08" stroke-width="2.2"/></g>
<g data-key="pts"><circle cx="108" cy="312" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="108" y="316.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">1</text><circle cx="146" cy="168" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="146" y="172.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">2</text><circle cx="184" cy="276" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="184" y="280.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">3</text><circle cx="260" cy="132" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="260" y="136.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">5</text><circle cx="298" cy="240" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="298" y="244.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">6</text><circle cx="336" cy="348" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="336" y="352.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">7</text><circle cx="412" cy="312" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="412" y="316.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">9</text><circle cx="450" cy="276" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="450" y="280.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">10</text></g>
<g data-key="p8g" data-only="1"><circle cx="374" cy="204" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="374" y="208.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">8</text></g>
<g data-key="p8r" data-only="1"><circle cx="374" cy="204" r="11.5" fill="#C30B0A" stroke="#FFFFFF" stroke-width="1.5"/><text x="374" y="208.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">8</text></g>
<g data-key="p4" data-only="1"><circle cx="222" cy="384" r="11.5" fill="#73B222" stroke="#FFFFFF" stroke-width="1.5"/><text x="222" y="388.5" font-size="12" fill="#FFFFFF" text-anchor="middle" font-weight="700">4</text></g>
<g data-key="r8" data-only="1"><circle cx="374" cy="204" r="19" fill="none" stroke="#3576C0" stroke-width="2.2" stroke-dasharray="4 3"/><text x="374" y="178" font-size="12" fill="#2A5E9B" text-anchor="middle" font-weight="700">student 8</text></g>
<g data-key="r4" data-only="1"><circle cx="222" cy="384" r="19" fill="none" stroke="#3576C0" stroke-width="2.2" stroke-dasharray="4 3"/><text x="246" y="389" font-size="12" fill="#2A5E9B" text-anchor="start" font-weight="700">student 4 removed</text></g>
<g data-key="tO" data-only="1"><line x1="771.67" y1="107" x2="661.67" y2="183" stroke="#A8A296" stroke-width="1.6"/><text x="700.67" y="149" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">yes</text><line x1="661.67" y1="237" x2="588.33" y2="313" stroke="#A8A296" stroke-width="1.6"/><text x="609" y="279" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">yes</text><line x1="661.67" y1="237" x2="735" y2="313" stroke="#A8A296" stroke-width="1.6"/><text x="714.33" y="279" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">no</text><line x1="771.67" y1="107" x2="881.67" y2="183" stroke="#A8A296" stroke-width="1.6"/><text x="842.67" y="149" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">no</text><rect x="543.33" y="313" width="90" height="54" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="588.33" y="334" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">pass</text><circle cx="588.33" cy="354" r="5" fill="#73B222"/><rect x="690" y="313" width="90" height="54" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="735" y="334" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">fail</text><circle cx="709" cy="354" r="5" fill="#C30B0A"/><circle cx="722" cy="354" r="5" fill="#C30B0A"/><circle cx="735" cy="354" r="5" fill="#C30B0A"/><circle cx="748" cy="354" r="5" fill="#C30B0A"/><circle cx="761" cy="354" r="5" fill="#C30B0A"/><rect x="586.67" y="183" width="150" height="54" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="661.67" y="204" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">absences ≤ 2</text><circle cx="629.17" cy="224" r="5" fill="#73B222"/><circle cx="642.17" cy="224" r="5" fill="#C30B0A"/><circle cx="655.17" cy="224" r="5" fill="#C30B0A"/><circle cx="668.17" cy="224" r="5" fill="#C30B0A"/><circle cx="681.17" cy="224" r="5" fill="#C30B0A"/><circle cx="694.17" cy="224" r="5" fill="#C30B0A"/><rect x="836.67" y="183" width="90" height="54" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="881.67" y="204" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">pass</text><circle cx="862.17" cy="224" r="5" fill="#73B222"/><circle cx="875.17" cy="224" r="5" fill="#73B222"/><circle cx="888.17" cy="224" r="5" fill="#73B222"/><circle cx="901.17" cy="224" r="5" fill="#73B222"/><rect x="696.67" y="53" width="150" height="54" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="771.67" y="74" font-size="14.10" fill="#8F7406" text-anchor="middle" font-weight="700">hours ≤ 13</text><circle cx="713.17" cy="94" r="5" fill="#73B222"/><circle cx="726.17" cy="94" r="5" fill="#73B222"/><circle cx="739.17" cy="94" r="5" fill="#73B222"/><circle cx="752.17" cy="94" r="5" fill="#73B222"/><circle cx="765.17" cy="94" r="5" fill="#73B222"/><circle cx="778.17" cy="94" r="5" fill="#C30B0A"/><circle cx="791.17" cy="94" r="5" fill="#C30B0A"/><circle cx="804.17" cy="94" r="5" fill="#C30B0A"/><circle cx="817.17" cy="94" r="5" fill="#C30B0A"/><circle cx="830.17" cy="94" r="5" fill="#C30B0A"/></g>
<g data-key="tX" data-only="1"><line x1="771.67" y1="107" x2="661.67" y2="183" stroke="#A8A296" stroke-width="1.6"/><text x="700.67" y="149" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">yes</text><line x1="661.67" y1="237" x2="588.33" y2="313" stroke="#A8A296" stroke-width="1.6"/><text x="609" y="279" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">yes</text><line x1="661.67" y1="237" x2="735" y2="313" stroke="#A8A296" stroke-width="1.6"/><text x="714.33" y="279" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">no</text><line x1="771.67" y1="107" x2="881.67" y2="183" stroke="#A8A296" stroke-width="1.6"/><text x="842.67" y="149" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">no</text><rect x="543.33" y="313" width="90" height="54" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="588.33" y="334" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">fail</text><circle cx="581.83" cy="354" r="5" fill="#C30B0A"/><circle cx="594.83" cy="354" r="5" fill="#C30B0A"/><rect x="690" y="313" width="90" height="54" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="735" y="334" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">pass</text><circle cx="715.5" cy="354" r="5" fill="#73B222"/><circle cx="728.5" cy="354" r="5" fill="#73B222"/><circle cx="741.5" cy="354" r="5" fill="#73B222"/><circle cx="754.5" cy="354" r="5" fill="#73B222"/><rect x="586.67" y="183" width="150" height="54" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="661.67" y="204" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">hours ≤ 7</text><circle cx="629.17" cy="224" r="5" fill="#73B222"/><circle cx="642.17" cy="224" r="5" fill="#73B222"/><circle cx="655.17" cy="224" r="5" fill="#73B222"/><circle cx="668.17" cy="224" r="5" fill="#73B222"/><circle cx="681.17" cy="224" r="5" fill="#C30B0A"/><circle cx="694.17" cy="224" r="5" fill="#C30B0A"/><rect x="836.67" y="183" width="90" height="54" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="881.67" y="204" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">fail</text><circle cx="862.17" cy="224" r="5" fill="#C30B0A"/><circle cx="875.17" cy="224" r="5" fill="#C30B0A"/><circle cx="888.17" cy="224" r="5" fill="#C30B0A"/><circle cx="901.17" cy="224" r="5" fill="#C30B0A"/><rect x="696.67" y="53" width="150" height="54" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="771.67" y="74" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">absences ≤ 4.5</text><circle cx="713.17" cy="94" r="5" fill="#73B222"/><circle cx="726.17" cy="94" r="5" fill="#73B222"/><circle cx="739.17" cy="94" r="5" fill="#73B222"/><circle cx="752.17" cy="94" r="5" fill="#73B222"/><circle cx="765.17" cy="94" r="5" fill="#C30B0A"/><circle cx="778.17" cy="94" r="5" fill="#C30B0A"/><circle cx="791.17" cy="94" r="5" fill="#C30B0A"/><circle cx="804.17" cy="94" r="5" fill="#C30B0A"/><circle cx="817.17" cy="94" r="5" fill="#C30B0A"/><circle cx="830.17" cy="94" r="5" fill="#C30B0A"/></g>
<g data-key="tN" data-only="1"><line x1="735" y1="107" x2="625" y2="203" stroke="#A8A296" stroke-width="1.6"/><text x="664" y="159" font-size="10.16" fill="#5E5850" text-anchor="end" font-weight="400">yes</text><line x1="735" y1="107" x2="845" y2="203" stroke="#A8A296" stroke-width="1.6"/><text x="806" y="159" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">no</text><rect x="570" y="203" width="110" height="54" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="625" y="224" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">fail</text><circle cx="599" cy="244" r="5" fill="#C30B0A"/><circle cx="612" cy="244" r="5" fill="#C30B0A"/><circle cx="625" cy="244" r="5" fill="#C30B0A"/><circle cx="638" cy="244" r="5" fill="#C30B0A"/><circle cx="651" cy="244" r="5" fill="#C30B0A"/><rect x="790" y="203" width="110" height="54" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="845" y="224" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">pass</text><circle cx="825.5" cy="244" r="5" fill="#73B222"/><circle cx="838.5" cy="244" r="5" fill="#73B222"/><circle cx="851.5" cy="244" r="5" fill="#73B222"/><circle cx="864.5" cy="244" r="5" fill="#73B222"/><rect x="660" y="53" width="150" height="54" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="735" y="74" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">hours ≤ 13</text><circle cx="683" cy="94" r="5" fill="#73B222"/><circle cx="696" cy="94" r="5" fill="#73B222"/><circle cx="709" cy="94" r="5" fill="#73B222"/><circle cx="722" cy="94" r="5" fill="#73B222"/><circle cx="735" cy="94" r="5" fill="#C30B0A"/><circle cx="748" cy="94" r="5" fill="#C30B0A"/><circle cx="761" cy="94" r="5" fill="#C30B0A"/><circle cx="774" cy="94" r="5" fill="#C30B0A"/><circle cx="787" cy="94" r="5" fill="#C30B0A"/></g>
<g data-key="gtab" data-only="1"><text x="525" y="84" font-size="13" fill="#5E5850" text-anchor="start" font-weight="700">gain at the root</text><text x="820" y="84" font-size="13" fill="#5E5850" text-anchor="end" font-weight="700">before</text><text x="930" y="84" font-size="13" fill="#5E5850" text-anchor="end" font-weight="700">after</text><line x1="525" y1="94" x2="935" y2="94" stroke="#D8D4C8" stroke-width="1"/><text x="525" y="124" font-size="14" fill="#111111" text-anchor="start" font-weight="700">hours ≤ 13</text><text x="820" y="124" font-size="14" fill="#8F7406" text-anchor="end" font-weight="700">0.610</text><text x="930" y="124" font-size="14" fill="#5E5850" text-anchor="end" font-weight="400">0.256</text><text x="525" y="156" font-size="14" fill="#111111" text-anchor="start" font-weight="700">absences ≤ 4.5</text><text x="820" y="156" font-size="14" fill="#5E5850" text-anchor="end" font-weight="400">0.125</text><text x="930" y="156" font-size="14" fill="#8F7406" text-anchor="end" font-weight="700">0.420</text><text x="525" y="188" font-size="14" fill="#111111" text-anchor="start" font-weight="400">hours ≤ 17</text><text x="820" y="188" font-size="14" fill="#5E5850" text-anchor="end" font-weight="400">0.236</text><text x="930" y="188" font-size="14" fill="#5E5850" text-anchor="end" font-weight="400">0.322</text><text x="525" y="220" font-size="14" fill="#111111" text-anchor="start" font-weight="400">absences ≤ 2.5</text><text x="820" y="220" font-size="14" fill="#5E5850" text-anchor="end" font-weight="400">0.236</text><text x="930" y="220" font-size="14" fill="#5E5850" text-anchor="end" font-weight="400">0.322</text><text x="525" y="252" font-size="14" fill="#111111" text-anchor="start" font-weight="400">hours ≤ 7</text><text x="820" y="252" font-size="14" fill="#5E5850" text-anchor="end" font-weight="400">0.396</text><text x="930" y="252" font-size="14" fill="#5E5850" text-anchor="end" font-weight="400">0.281</text><text x="525" y="300" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">yellow marks the winner before and after</text></g>
<g data-key="B" data-only="1"><circle cx="355" cy="168" r="12.5" fill="#FFFFFF" stroke="#3576C0" stroke-width="2.8"/><text x="355" y="173" font-size="13" fill="#3576C0" text-anchor="middle" font-weight="700">B</text></g>
<g data-key="vX" data-only="1"><text x="525" y="470" font-size="14" fill="#2A5E9B" text-anchor="start" font-weight="700">B (15 h, 7 absences): “will pass” before, “will fail” now</text></g>
<g data-key="forest" data-only="1"><rect x="0" y="0" width="960" height="500" rx="0" fill="#FFFFFF" stroke="none" stroke-width="0"/><rect x="14" y="52" width="302" height="380" rx="12" fill="#FAFAF7" stroke="#D8D4C8" stroke-width="1.2"/><text x="165" y="78" font-size="14" fill="#111111" text-anchor="middle" font-weight="700">original data</text><line x1="189.17" y1="135" x2="116.67" y2="205" stroke="#A8A296" stroke-width="1.6"/><text x="136.92" y="174" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">yes</text><line x1="116.67" y1="255" x2="68.33" y2="325" stroke="#A8A296" stroke-width="1.6"/><text x="76.5" y="294" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">yes</text><line x1="116.67" y1="255" x2="165" y2="325" stroke="#A8A296" stroke-width="1.6"/><text x="156.83" y="294" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">no</text><line x1="189.17" y1="135" x2="261.67" y2="205" stroke="#A8A296" stroke-width="1.6"/><text x="241.42" y="174" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">no</text><rect x="26.33" y="325" width="84" height="50" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="68.33" y="344" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">pass</text><circle cx="68.33" cy="364" r="5" fill="#73B222"/><rect x="123" y="325" width="84" height="50" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="165" y="344" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">fail</text><circle cx="139" cy="364" r="5" fill="#C30B0A"/><circle cx="152" cy="364" r="5" fill="#C30B0A"/><circle cx="165" cy="364" r="5" fill="#C30B0A"/><circle cx="178" cy="364" r="5" fill="#C30B0A"/><circle cx="191" cy="364" r="5" fill="#C30B0A"/><rect x="56.67" y="205" width="120" height="50" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="116.67" y="224" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">absences ≤ 2</text><circle cx="84.17" cy="244" r="5" fill="#73B222"/><circle cx="97.17" cy="244" r="5" fill="#C30B0A"/><circle cx="110.17" cy="244" r="5" fill="#C30B0A"/><circle cx="123.17" cy="244" r="5" fill="#C30B0A"/><circle cx="136.17" cy="244" r="5" fill="#C30B0A"/><circle cx="149.17" cy="244" r="5" fill="#C30B0A"/><rect x="219.67" y="205" width="84" height="50" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="261.67" y="224" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">pass</text><circle cx="242.17" cy="244" r="5" fill="#73B222"/><circle cx="255.17" cy="244" r="5" fill="#73B222"/><circle cx="268.17" cy="244" r="5" fill="#73B222"/><circle cx="281.17" cy="244" r="5" fill="#73B222"/><rect x="120.17" y="85" width="138" height="50" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="189.17" y="104" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">hours ≤ 13</text><circle cx="130.67" cy="124" r="5" fill="#73B222"/><circle cx="143.67" cy="124" r="5" fill="#73B222"/><circle cx="156.67" cy="124" r="5" fill="#73B222"/><circle cx="169.67" cy="124" r="5" fill="#73B222"/><circle cx="182.67" cy="124" r="5" fill="#73B222"/><circle cx="195.67" cy="124" r="5" fill="#C30B0A"/><circle cx="208.67" cy="124" r="5" fill="#C30B0A"/><circle cx="221.67" cy="124" r="5" fill="#C30B0A"/><circle cx="234.67" cy="124" r="5" fill="#C30B0A"/><circle cx="247.67" cy="124" r="5" fill="#C30B0A"/><rect x="85" y="392" width="160" height="30" rx="15" fill="#EEF6E2" stroke="#73B222" stroke-width="1.5"/><text x="165" y="412" font-size="12.18" fill="#5F9420" text-anchor="middle" font-weight="700">B: will pass</text><rect x="329" y="52" width="302" height="380" rx="12" fill="#FAFAF7" stroke="#D8D4C8" stroke-width="1.2"/><text x="480" y="78" font-size="14" fill="#111111" text-anchor="middle" font-weight="700">student 8 has another label</text><line x1="504.17" y1="135" x2="431.67" y2="205" stroke="#A8A296" stroke-width="1.6"/><text x="451.92" y="174" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">yes</text><line x1="431.67" y1="255" x2="383.33" y2="325" stroke="#A8A296" stroke-width="1.6"/><text x="391.5" y="294" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">yes</text><line x1="431.67" y1="255" x2="480" y2="325" stroke="#A8A296" stroke-width="1.6"/><text x="471.83" y="294" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">no</text><line x1="504.17" y1="135" x2="576.67" y2="205" stroke="#A8A296" stroke-width="1.6"/><text x="556.42" y="174" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">no</text><rect x="341.33" y="325" width="84" height="50" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="383.33" y="344" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">fail</text><circle cx="376.83" cy="364" r="5" fill="#C30B0A"/><circle cx="389.83" cy="364" r="5" fill="#C30B0A"/><rect x="438" y="325" width="84" height="50" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="480" y="344" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">pass</text><circle cx="460.5" cy="364" r="5" fill="#73B222"/><circle cx="473.5" cy="364" r="5" fill="#73B222"/><circle cx="486.5" cy="364" r="5" fill="#73B222"/><circle cx="499.5" cy="364" r="5" fill="#73B222"/><rect x="371.67" y="205" width="120" height="50" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="431.67" y="224" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">hours ≤ 7</text><circle cx="399.17" cy="244" r="5" fill="#73B222"/><circle cx="412.17" cy="244" r="5" fill="#73B222"/><circle cx="425.17" cy="244" r="5" fill="#73B222"/><circle cx="438.17" cy="244" r="5" fill="#73B222"/><circle cx="451.17" cy="244" r="5" fill="#C30B0A"/><circle cx="464.17" cy="244" r="5" fill="#C30B0A"/><rect x="534.67" y="205" width="84" height="50" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="576.67" y="224" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">fail</text><circle cx="557.17" cy="244" r="5" fill="#C30B0A"/><circle cx="570.17" cy="244" r="5" fill="#C30B0A"/><circle cx="583.17" cy="244" r="5" fill="#C30B0A"/><circle cx="596.17" cy="244" r="5" fill="#C30B0A"/><rect x="435.17" y="85" width="138" height="50" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="504.17" y="104" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">absences ≤ 4.5</text><circle cx="445.67" cy="124" r="5" fill="#73B222"/><circle cx="458.67" cy="124" r="5" fill="#73B222"/><circle cx="471.67" cy="124" r="5" fill="#73B222"/><circle cx="484.67" cy="124" r="5" fill="#73B222"/><circle cx="497.67" cy="124" r="5" fill="#C30B0A"/><circle cx="510.67" cy="124" r="5" fill="#C30B0A"/><circle cx="523.67" cy="124" r="5" fill="#C30B0A"/><circle cx="536.67" cy="124" r="5" fill="#C30B0A"/><circle cx="549.67" cy="124" r="5" fill="#C30B0A"/><circle cx="562.67" cy="124" r="5" fill="#C30B0A"/><rect x="400" y="392" width="160" height="30" rx="15" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.5"/><text x="480" y="412" font-size="14" fill="#9C0908" text-anchor="middle" font-weight="700">B: will fail</text><rect x="644" y="52" width="302" height="380" rx="12" fill="#FAFAF7" stroke="#D8D4C8" stroke-width="1.2"/><text x="795" y="78" font-size="12.07" fill="#111111" text-anchor="middle" font-weight="700">without student 4</text><line x1="795" y1="135" x2="722.5" y2="205" stroke="#A8A296" stroke-width="1.6"/><text x="742.75" y="174" font-size="12" fill="#5E5850" text-anchor="end" font-weight="400">yes</text><line x1="795" y1="135" x2="867.5" y2="205" stroke="#A8A296" stroke-width="1.6"/><text x="847.25" y="174" font-size="12" fill="#5E5850" text-anchor="start" font-weight="400">no</text><rect x="680.5" y="205" width="84" height="50" rx="10" fill="#FCE9E9" stroke="#C30B0A" stroke-width="1.6"/><text x="722.5" y="224" font-size="15" fill="#9C0908" text-anchor="middle" font-weight="700">fail</text><circle cx="696.5" cy="244" r="5" fill="#C30B0A"/><circle cx="709.5" cy="244" r="5" fill="#C30B0A"/><circle cx="722.5" cy="244" r="5" fill="#C30B0A"/><circle cx="735.5" cy="244" r="5" fill="#C30B0A"/><circle cx="748.5" cy="244" r="5" fill="#C30B0A"/><rect x="825.5" y="205" width="84" height="50" rx="10" fill="#EEF6E2" stroke="#73B222" stroke-width="1.6"/><text x="867.5" y="224" font-size="15" fill="#5F9420" text-anchor="middle" font-weight="700">pass</text><circle cx="848" cy="244" r="5" fill="#73B222"/><circle cx="861" cy="244" r="5" fill="#73B222"/><circle cx="874" cy="244" r="5" fill="#73B222"/><circle cx="887" cy="244" r="5" fill="#73B222"/><rect x="732" y="85" width="126" height="50" rx="10" fill="#FFFBEB" stroke="#C29E08" stroke-width="1.6"/><text x="795" y="104" font-size="15" fill="#8F7406" text-anchor="middle" font-weight="700">hours ≤ 13</text><circle cx="743" cy="124" r="5" fill="#73B222"/><circle cx="756" cy="124" r="5" fill="#73B222"/><circle cx="769" cy="124" r="5" fill="#73B222"/><circle cx="782" cy="124" r="5" fill="#73B222"/><circle cx="795" cy="124" r="5" fill="#C30B0A"/><circle cx="808" cy="124" r="5" fill="#C30B0A"/><circle cx="821" cy="124" r="5" fill="#C30B0A"/><circle cx="834" cy="124" r="5" fill="#C30B0A"/><circle cx="847" cy="124" r="5" fill="#C30B0A"/><rect x="715" y="392" width="160" height="30" rx="15" fill="#EEF6E2" stroke="#73B222" stroke-width="1.5"/><text x="795" y="412" font-size="14" fill="#5F9420" text-anchor="middle" font-weight="700">B: will pass</text><text x="480" y="30" font-size="14" fill="#5E5850" text-anchor="middle" font-weight="700">three trees on three slightly different datasets</text><text x="480" y="466" font-size="15" fill="#111111" text-anchor="middle" font-weight="700">vote for student B: 2 to 1, the answer is “will pass”</text></g>
<text x="40" y="490" font-size="13" fill="#5E5850" text-anchor="start" font-weight="400">one changed label or one removed student changes the whole tree</text>
</svg>
  </div>
  <div class="stage-bar">
    <button type="button" data-nav="prev">← Back</button>
    <button type="button" data-nav="next">Next →</button>
    <div class="stage-progress"></div>
    <div class="stage-counter"></div>
  </div>
  <div class="stage-notes">
    <div class="step-panel" data-on="ax reg0 pts p8g p4 tO r8" data-focus="r8">
      <div class="step-kicker">Step 1 · the original tree</div>
      <h4>Take our tree and student 8</h4>
      <p>This is the tree from the first parts: “hours ≤ 13” at the root, the question about absences on the left. Student 8 studied for 16 hours, missed 6 classes and passed.</p>
<p>Suppose there is an error in the grade sheet and student 8 actually failed. One label out of ten changes, and the points themselves stay in place.</p>
    </div>
    <div class="step-panel" data-on="ax reg0 pts p8r p4 r8 gtab" data-focus="p8r gtab">
      <div class="step-kicker">Step 2 · recomputing the gains</div>
      <h4>One label changes the winner at the root</h4>
      <p>Let us recompute the gain at the root. For the threshold “hours ≤ 13” the right group is no longer pure: it now has 3 students who passed out of 4, and the gain fell from 0.610 to 0.256.</p>
<p>Meanwhile “absences ≤ 4.5” rose from 0.125 to 0.420: all students with five or more absences have now failed. It becomes the new root.</p>
    </div>
    <div class="step-panel" data-on="ax regX pts p8r p4 tX" data-focus="tX regX">
      <div class="step-kicker">Step 3 · the new tree</div>
      <h4>The whole tree was rebuilt</h4>
      <p>The new tree first asks about absences and only then about hours: “absences ≤ 4.5”, then “hours ≤ 7”. On the plane the boundary has turned: the main line used to be vertical, now it is horizontal.</p>
<p>The change of one label went through the whole recursion. A different question at the root means different groups in the branches, and those groups have their own winning thresholds.</p>
    </div>
    <div class="step-panel" data-on="ax regX pts p8r p4 tX B vX" data-focus="B vX">
      <div class="step-kicker">Step 4 · different answers</div>
      <h4>Student B gets a different answer</h4>
      <p>Student B from part 2 (15 hours, 7 absences) “will pass” by the old tree and “will fail” by the new one: B has more than 4.5 absences, and that is a leaf right away.</p>
<p>The answer about one new student depends on how the outcome of one of the ten old students was recorded. This property of a single tree is called high variance: the model changes a lot when the training set changes a little.</p>
    </div>
    <div class="step-panel" data-on="ax regN pts p8g tN r4" data-focus="tN regN r4">
      <div class="step-kicker">Step 5 · without one student</div>
      <h4>Remove student 4, and the second question disappears</h4>
      <p>Let us restore the label of student 8 but remove student 4 from the data (8 hours, 1 absence, passed). Without this student, the single threshold “hours ≤ 13” is enough to make both groups pure.</p>
<p>The tree is reduced to one question, and absences no longer affect the answer at all. The “will pass” zone in the bottom left corner is gone.</p>
    </div>
    <div class="step-panel" data-on="forest" data-focus="forest">
      <div class="step-kicker">Step 6 · the way out: many trees</div>
      <h4>Trees trained on different datasets vote</h4>
      <p>Here are the three trees obtained above on three slightly different versions of the data. For student B two of them answer “will pass” and one answers “will fail”. If we take the majority answer, an error in one label no longer affects the result.</p>
<p>Random forest is built on this: hundreds of trees are trained on random subsamples of the objects, each node may choose its threshold only from a random part of the features, and the answers are averaged. Each tree is still unstable, but the average over many trees changes much less when one label changes.</p>
    </div>
  </div>
</div>
<p class="stage-hint">Focus the scene and use the ← → keys to step through it.</p>

<p>
  Limiting the depth does not help with this problem: a tree of depth 2 on the data with the changed label is exactly the new tree from the third step. Instability is treated by averaging many trees. In bagging and random forest, the trees are trained independently on different random samples and vote. In gradient boosting, shallow trees are built one after another, and each corrects the errors of the sum of the previous ones. These are topics for separate articles.
</p>

## Part 9. Code: a tree from scratch and a check in sklearn

### A tree in pure Python

<p>
  Let us start with the shortest version: everything covered above fits in four functions. <code>entropy</code> computes the entropy of a group, <code>best_split</code> tries the midpoint thresholds for both features, <code>build</code> builds the tree recursively and stores it in nested dictionaries, and <code>predict</code> sends an object down from the root to a leaf.
</p>

```python
from math import log2

# study hours, absences, passed (1) or not (0)
data = [(2, 3, 0), (4, 7, 0), (6, 4, 0), (8, 1, 1), (10, 8, 0),
        (12, 5, 0), (14, 2, 1), (16, 6, 1), (18, 3, 1), (20, 4, 1)]
names = ["hours", "absences"]


def entropy(rows):
    p = sum(r[2] for r in rows) / len(rows)          # share of those who passed
    return -sum(q * log2(q) for q in (p, 1 - p) if q > 0)


def best_split(rows):
    """Try all thresholds for both features and return the best one."""
    best = None
    for f in (0, 1):
        values = sorted({r[f] for r in rows})
        for a, b in zip(values, values[1:]):
            t = (a + b) / 2                            # threshold halfway between neighbors
            left = [r for r in rows if r[f] <= t]
            right = [r for r in rows if r[f] > t]
            child = (len(left) * entropy(left) + len(right) * entropy(right)) / len(rows)
            gain = entropy(rows) - child
            if best is None or gain > best[0]:
                best = (gain, f, t, left, right)
    return best


def build(rows, depth=0, max_depth=None):
    passed = sum(r[2] for r in rows)
    split = best_split(rows)
    if entropy(rows) == 0 or depth == max_depth or split is None:
        return {"leaf": int(passed * 2 > len(rows)), "passed": passed, "n": len(rows)}
    gain, f, t, left, right = split
    return {"feature": f, "threshold": t, "gain": gain,
            "left": build(left, depth + 1, max_depth),
            "right": build(right, depth + 1, max_depth)}


def predict(node, x):
    while "leaf" not in node:
        node = node["left"] if x[node["feature"]] <= node["threshold"] else node["right"]
    return node["leaf"]


def show(node, indent=""):
    if "leaf" in node:
        answer = "passed" if node["leaf"] else "failed"
        print(f"{indent}leaf: {answer} ({node['passed']} of {node['n']})")
        return
    print(f"{indent}{names[node['feature']]} <= {node['threshold']:g}  (gain {node['gain']:.3f})")
    show(node["left"], indent + "  ")
    show(node["right"], indent + "  ")


tree = build(data)
show(tree)
print("student A (11 h, 1 absence):", predict(tree, (11, 1)))
print("student B (15 h, 7 absences):", predict(tree, (15, 7)))
```

<p>The output matches the tree from part 1 and the numbers from parts 4 and 5:</p>

```text
hours <= 13  (gain 0.610)
  absences <= 2  (gain 0.650)
    leaf: passed (1 of 1)
    leaf: failed (0 of 5)
  leaf: passed (4 of 4)
student A (11 h, 1 absence): 1
student B (15 h, 7 absences): 1
```

### The same tree as a class

<p>
  The algorithm is the same, only the packaging changes. A node becomes a <code>Node</code> object: it stores the question (feature index and threshold), the counts of training objects and two branches; a leaf differs from an internal node only in that it has no question. The model becomes a class with the same interface as in <code>sklearn</code>: hyperparameters are set in the constructor, training happens in <code>fit</code>, prediction in <code>predict</code> and <code>predict_proba</code>.
</p>

<p>
  Compared with the functions, three things were added. The impurity measure can be chosen with the <code>criterion</code> parameter, because <code>_best_split</code> calls it through <code>self.impurity</code> and does not depend on which one was selected. The <code>min_samples_leaf</code> parameter is checked during the search itself: a threshold that leaves too few objects in one of the groups is skipped. The <code>score</code> method computes the share of correct answers.
</p>

```python
from dataclasses import dataclass
from math import log2


def entropy(labels):
    p = sum(labels) / len(labels)
    return -sum(q * log2(q) for q in (p, 1 - p) if q > 0)


def gini(labels):
    p = sum(labels) / len(labels)
    return 1 - p ** 2 - (1 - p) ** 2


@dataclass
class Node:
    n: int                            # how many training objects reached the node
    passed: int                       # how many of them are class 1
    feature: int | None = None        # the node's question: feature index
    threshold: float | None = None    # and threshold
    gain: float = 0.0                 # the gain with which the question won
    left: "Node | None" = None        # “yes” branch: x[feature] <= threshold
    right: "Node | None" = None       # “no” branch:  x[feature] >  threshold

    @property
    def is_leaf(self):
        return self.feature is None

    @property
    def proba(self):                  # share of class 1: the probability the leaf returns
        return self.passed / self.n


class DecisionTreeScratch:
    def __init__(self, criterion="entropy", max_depth=None, min_samples_leaf=1):
        self.impurity = {"entropy": entropy, "gini": gini}[criterion]
        self.max_depth = max_depth
        self.min_samples_leaf = min_samples_leaf
        self.root = None

    # ---------- training
    def fit(self, X, y):
        self.root = self._grow(list(X), list(y), depth=0)
        return self

    def _grow(self, X, y, depth):
        node = Node(n=len(y), passed=sum(y))
        if self.impurity(y) == 0 or depth == self.max_depth:
            return node                                   # pure node or depth limit
        split = self._best_split(X, y)
        if split is None:
            return node                                   # no valid threshold
        node.feature, node.threshold, node.gain = split
        yes = [x[node.feature] <= node.threshold for x in X]
        node.left = self._grow([x for x, s in zip(X, yes) if s], [t for t, s in zip(y, yes) if s], depth + 1)
        node.right = self._grow([x for x, s in zip(X, yes) if not s], [t for t, s in zip(y, yes) if not s], depth + 1)
        return node

    def _best_split(self, X, y):
        parent, best = self.impurity(y), None
        for f in range(len(X[0])):
            values = sorted({x[f] for x in X})
            for a, b in zip(values, values[1:]):
                t = (a + b) / 2
                left = [yi for x, yi in zip(X, y) if x[f] <= t]
                right = [yi for x, yi in zip(X, y) if x[f] > t]
                if min(len(left), len(right)) < self.min_samples_leaf:
                    continue                              # the hyperparameter forbids such a leaf
                child = (len(left) * self.impurity(left) + len(right) * self.impurity(right)) / len(y)
                if best is None or parent - child > best[2]:
                    best = (f, t, parent - child)
        return best

    # ---------- prediction
    def _leaf(self, x):
        node = self.root
        while not node.is_leaf:
            node = node.left if x[node.feature] <= node.threshold else node.right
        return node

    def predict_proba(self, X):
        return [self._leaf(x).proba for x in X]

    def predict(self, X):
        return [int(p > 0.5) for p in self.predict_proba(X)]

    def score(self, X, y):
        return sum(p == t for p, t in zip(self.predict(X), y)) / len(y)

    # ---------- printing
    def show(self, names, node=None, indent=""):
        node = node or self.root
        if node.is_leaf:
            answer = "passed" if node.proba > 0.5 else "failed"
            print(f"{indent}leaf: {answer} ({node.passed} of {node.n})")
            return
        print(f"{indent}{names[node.feature]} <= {node.threshold:g}  (gain {node.gain:.3f})")
        self.show(names, node.left, indent + "  ")
        self.show(names, node.right, indent + "  ")


if __name__ == "__main__":
    # study hours, absences, passed
    data = [(2, 3, 0), (4, 7, 0), (6, 4, 0), (8, 1, 1), (10, 8, 0),
            (12, 5, 0), (14, 2, 1), (16, 6, 1), (18, 3, 1), (20, 4, 1)]
    names = ["hours", "absences"]
    X = [(h, a) for h, a, _ in data]
    y = [s for _, _, s in data]

    tree = DecisionTreeScratch(criterion="entropy").fit(X, y)
    tree.show(names)
    print(tree.predict([(11, 1), (15, 7)]), tree.predict_proba([(11, 1)]))

    DecisionTreeScratch(criterion="gini").fit(X, y).show(names)

    # overfitting: student 11 and the six new students from part 7
    X11, y11 = X + [(5, 8)], y + [1]
    X_new = [(3, 9), (7, 9), (10, 1), (17, 4), (11, 4), (18, 7)]
    y_new = [0, 0, 1, 1, 0, 1]
    for params in ({}, {"max_depth": 2}, {"min_samples_leaf": 2}):
        model = DecisionTreeScratch(**params).fit(X11, y11)
        print(f"{str(params):24} training {model.score(X11, y11):.2f}  new {model.score(X_new, y_new):.2f}")
```

```text
hours <= 13  (gain 0.610)
  absences <= 2  (gain 0.650)
    leaf: passed (1 of 1)
    leaf: failed (0 of 5)
  leaf: passed (4 of 4)
[1, 1] [1.0]
hours <= 13  (gain 0.333)
  absences <= 2  (gain 0.278)
    leaf: passed (1 of 1)
    leaf: failed (0 of 5)
  leaf: passed (4 of 4)
{}                       training 1.00  new 0.67
{'max_depth': 2}         training 0.91  new 1.00
{'min_samples_leaf': 2}  training 0.91  new 0.67
```

<p>
  The first two trees repeat parts 1 and 6: with entropy and with Gini the questions are the same, and only the gains differ, 0.610 and 1/3 at the root. The last three lines repeat part 7: without limits, 11 of 11 on training and 4 of 6 on new students; with <code>max_depth=2</code>, 10 of 11 and 6 of 6.
</p>

<p>
  With <code>min_samples_leaf=2</code> the result on new students did not improve. This parameter forbids a leaf holding only student 11, but it also forbids a leaf holding only student 4, the reason the tree asked about absences. So the question about absences disappears, and the tree splits the left branch by hours only: “hours ≤ 4.5”, then “hours ≤ 9”. The leaf between these thresholds receives students 3, 4 and 11, and it answers “passed” by a majority of 2 out of 3. The new students (7 h, 9 absences) and (10 h, 1 absence) get wrong answers, so it is again 4 of 6. Which limit suits the data is not known in advance: it is chosen by quality on a held-out set.
</p>

### The same in sklearn

<p>
  <code>DecisionTreeClassifier</code> with <code>criterion="entropy"</code> builds the same tree. The <code>export_text</code> function prints it node by node, and <code>show_weights=True</code> adds the number of objects of each class in a leaf: the first number is for class 0 (“failed”), the second for class 1.
</p>

```python
import numpy as np
from sklearn.tree import DecisionTreeClassifier, export_text
from tree_scratch import data, names

X = np.array([r[:2] for r in data])
y = np.array([r[2] for r in data])

clf = DecisionTreeClassifier(criterion="entropy", random_state=0)
clf.fit(X, y)
print(export_text(clf, feature_names=names, show_weights=True))
print(clf.predict([[11, 1], [15, 7]]))
print(clf.predict_proba([[11, 1]]))
```

```text
|--- hours <= 13.00
|   |--- absences <= 2.00
|   |   |--- weights: [0.00, 1.00] class: 1
|   |--- absences >  2.00
|   |   |--- weights: [5.00, 0.00] class: 0
|--- hours >  13.00
|   |--- weights: [0.00, 4.00] class: 1

[1 1]
[[0. 1.]]
```

<p>
  For student A <code>predict_proba</code> returns <span class="math-inline" data-tex="[0;\ 1]"></span>: these are the class shares in the leaf, which holds one student, and that student passed. It is the same confidence based on a single object that we discussed in part 2. On the data with the 11th student the library also reproduces the results of our class: without limits, depth 4 and 5 leaves; with <code>max_depth=2</code>, 10 of 11 on training and 6 of 6 on new students; and with <code>min_samples_leaf=2</code>, the same tree with questions about hours only.
</p>

## Part 10. Summary

<p>
  Let us compare the tree with logistic regression trained on the same features.
</p>

<div class="dt-table"><table class="shape-table">
  <tr><th></th><th>Logistic regression</th><th>Decision tree</th></tr>
  <tr><td>Class boundary</td><td>one straight line</td><td>a staircase of segments parallel to the axes</td></tr>
  <tr><td>What is learned</td><td>weights and bias</td><td>feature and threshold in each node, class shares in the leaves</td></tr>
  <tr><td>How it is trained</td><td>gradient descent on log loss</td><td>greedy threshold search by information gain</td></tr>
  <tr><td>Feature scale</td><td>affects training</td><td>has no effect</td></tr>
  <tr><td>Probability</td><td>sigmoid of a linear combination</td><td>class share in the leaf</td></tr>
  <tr><td>Weak point</td><td>the boundary can only be a straight line</td><td>overfitting and instability</td></tr>
</table></div>

### What you should be able to reproduce from memory

<ul>
  <li>Tree prediction: go down from the root to a leaf, with one comparison “feature ≤ threshold” in each node.</li>
  <li>A leaf answers with the majority of its training objects; the probability equals the class share.</li>
  <li>Entropy <span class="math-inline" data-tex="H = -\sum_k p_k\log_2 p_k"></span>: zero for a pure node, one for two equally represented classes.</li>
  <li>Information gain <span class="math-inline" data-tex="IG = H - \frac{n_L}{n}H_L - \frac{n_R}{n}H_R"></span>; at the root of our tree it is 0.610.</li>
  <li>Candidate thresholds: the midpoints between neighboring distinct values of a feature.</li>
  <li>Building is greedy and recursive; it stops when a node is pure or when a hyperparameter says so.</li>
  <li>Gini <span class="math-inline" data-tex="G = 1 - \sum_k p_k^2"></span> ranks thresholds almost the same way as entropy.</li>
  <li>Without limits the tree fits its leaves to individual points; <code>max_depth</code> and <code>min_samples_leaf</code> prevent this.</li>
  <li>One changed label can change the root question, and the whole tree with it; this is why in practice trees are combined into ensembles.</li>
</ul>

<p>
  The article did not cover regression trees (a leaf stores the mean of the target, and variance is used instead of entropy), categorical features and missing values in the data.
</p>

<p class="tiny">
  Based on the interactive article <a href="https://mlu-explain.github.io/decision-tree/">Decision Trees</a> from MLU-Explain (Jared Wilber, Lucía Santamaría). Sources: C. Shannon, “A Mathematical Theory of Communication”, 1948; L. Breiman, J. Friedman, R. Olshen, C. Stone, “Classification and Regression Trees”, 1984; J. R. Quinlan, “Induction of Decision Trees”, 1986.
</p>
