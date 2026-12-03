---
title: 'Artificial Neuron'
type: landing
url: /ai/foundations/artificial-neuron/
design:
  spacing: '3rem'
sections:
  - block: markdown
    content:
      title: ''
      text: |-
        <style>
        .mp-detail { --mp-title: #232b25; --mp-text: #3d433b; --mp-muted: #555c51; --mp-accent: #415c52; --mp-line: #d3cbb9; --mp-ex: #38764c; --mp-in: #a34a4a; width: min(46rem, calc(100vw - 3.5rem)); max-width: 100%; margin: 0 auto; color: var(--mp-text); line-height: 1.7; }
        html.dark .mp-detail, body.dark .mp-detail, [data-theme="dark"] .mp-detail, [data-color-mode="dark"] .mp-detail { --mp-title: #f7f3e9; --mp-text: #e5e4da; --mp-muted: #c3c9bd; --mp-accent: #b9d4c1; --mp-line: #4d5a50; --mp-ex: #9ac9a4; --mp-in: #e3a6a6; }
        .mp-detail, .mp-detail * { box-sizing: border-box; }
        .mp-detail a { color: var(--mp-accent) !important; font-weight: 600; text-decoration: none; overflow-wrap: anywhere; }
        .mp-detail a:hover { text-decoration: underline; }
        .mp-detail .mp-header { text-align: center; margin: 1.5rem 0 2rem; padding-bottom: 1.5rem; border-bottom: 1px solid var(--mp-line); }
        .mp-detail h1 { color: var(--mp-title) !important; font-size: clamp(1.75rem, 4.5vw, 2.25rem); margin: 0 0 .65rem; }
        .mp-detail h2 { color: var(--mp-title) !important; font-size: 1.35rem; margin: 0 0 .75rem; }
        .mp-detail p { margin: 0 0 .8rem; color: var(--mp-text); }
        .mp-detail .mp-year { color: var(--mp-accent); font-weight: 700; }
        .mp-detail .mp-authors { color: var(--mp-muted); font-style: italic; }
        .mp-detail section { padding: 0 0 1.5rem; margin: 0 0 1.5rem; border-bottom: 1px solid var(--mp-line); }
        .mp-detail section:last-child { border-bottom: 0; }
        .mp-detail .mp-equation { overflow-x: auto; padding: 1rem .25rem; }
        .mp-detail math { font-size: 1.05rem; }
        .mp-detail .mp-symbols { display: grid; grid-template-columns: max-content minmax(0,1fr); gap: .3rem 1rem; margin: .75rem 0; }
        .mp-detail .mp-symbols dt, .mp-detail .mp-symbols dd { margin: 0; }
        .mp-detail .mp-diagram { width: 100%; max-width: 480px; margin: 1rem auto; }
        .mp-detail .mp-diagram svg { display: block; width: 100%; height: auto; }
        .mp-detail .mp-ex { color: var(--mp-ex); }
        .mp-detail .mp-in { color: var(--mp-in); }
        </style>
        <div class="mp-detail">
          <a href="/ai/foundations/">← Foundations of AI</a>
          <header class="mp-header">
            <h1>Artificial Neuron</h1>
            <p class="mp-year">1943</p>
            <p class="mp-authors">Warren McCulloch and Walter Pitts</p>
          </header>
          <section>
            <h2>Historical Background</h2>
            <p>McCulloch and Pitts sought to describe neural activity using mathematical logic. Their binary model showed how networks of idealized neurons could perform logical operations, connecting neurophysiology with computation.</p>
          </section>
          <section>
            <h2>McCulloch–Pitts Neuron</h2>
            <p>The original threshold-and-inhibition model can be written in modern notation as follows.</p>
            <div class="mp-equation">
              <math xmlns="http://www.w3.org/1998/Math/MathML" display="block" aria-label="y of t plus one equals one if the sum of excitatory inputs is at least theta and the sum of inhibitory inputs is zero, and zero otherwise">
                <mrow><mi>y</mi><mo>(</mo><mi>t</mi><mo>+</mo><mn>1</mn><mo>)</mo><mo>=</mo><mo stretchy="true">{</mo><mtable columnalign="left left" rowspacing="0.7em"><mtr><mtd><mn>1</mn><mo>,</mo></mtd><mtd><mtable columnalign="left" rowspacing="0.25em"><mtr><mtd><mrow><munder><mo>∑</mo><mrow><mi>i</mi><mo>∈</mo><mi>E</mi></mrow></munder><msub><mi>x</mi><mi>i</mi></msub><mo>(</mo><mi>t</mi><mo>)</mo><mo>≥</mo><mi>θ</mi></mrow></mtd></mtr><mtr><mtd><mtext>and </mtext><mrow><munder><mo>∑</mo><mrow><mi>j</mi><mo>∈</mo><mi>I</mi></mrow></munder><msub><mi>x</mi><mi>j</mi></msub><mo>(</mo><mi>t</mi><mo>)</mo><mo>=</mo><mn>0</mn></mrow></mtd></mtr></mtable></mtd></mtr><mtr><mtd><mn>0</mn><mo>,</mo></mtd><mtd><mtext>otherwise.</mtext></mtd></mtr></mtable></mrow>
              </math>
            </div>
            <dl class="mp-symbols">
              <dt><i>x</i><sub>i</sub>(<i>t</i>) ∈ {0, 1}</dt><dd>Binary input at time <i>t</i>.</dd>
              <dt><i>y</i>(<i>t</i>+1) ∈ {0, 1}</dt><dd>Binary neuron output at the next time step.</dd>
              <dt>θ</dt><dd>Fixed activation threshold.</dd>
              <dt><i>E</i></dt><dd>Set of excitatory input indices.</dd>
              <dt><i>I</i></dt><dd>Set of inhibitory input indices.</dd>
            </dl>
          </section>
          <section>
            <h2>Excitation and Inhibition</h2>
            <div class="mp-diagram">
              <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 260" role="img" aria-label="Three excitatory and two inhibitory inputs connected to a neuron">
                <g fill="none" stroke="var(--mp-ex)" stroke-width="1.8"><path d="M58 45 L205 114 M58 90 L199 125 M58 135 L199 136"/><circle cx="40" cy="45" r="18"/><circle cx="40" cy="90" r="18"/><circle cx="40" cy="135" r="18"/></g>
                <g fill="none" stroke="var(--mp-in)" stroke-width="1.8"><path d="M58 185 L207 151 M58 230 L216 164" stroke-dasharray="5 4"/><circle cx="40" cy="185" r="18"/><circle cx="40" cy="230" r="18"/></g>
                <g fill="currentColor" text-anchor="middle" font-size="14"><text x="40" y="50">x₁</text><text x="40" y="95">x₂</text><text x="40" y="140">x₃</text><text x="40" y="190">x₄</text><text x="40" y="235">x₅</text></g>
                <text x="95" y="25" font-size="13" fill="var(--mp-ex)">Excitation (E)</text><text x="95" y="250" font-size="13" fill="var(--mp-in)">Inhibition (I)</text>
                <circle cx="242" cy="135" r="43" fill="none" stroke="currentColor" stroke-width="1.5"/><text x="242" y="130" text-anchor="middle" fill="currentColor" font-size="14">Neuron</text><text x="242" y="150" text-anchor="middle" fill="currentColor" font-size="16">θ</text>
                <path d="M285 135 L355 135 L347 129 M355 135 L347 141" stroke="currentColor" stroke-width="1.5" fill="none"/><text x="372" y="140" fill="currentColor" font-size="16">y</text>
              </svg>
            </div>
            <p><strong class="mp-ex">Excitation.</strong> Active excitatory inputs contribute toward the threshold.</p>
            <p><strong class="mp-in">Inhibition.</strong> Any active inhibitory input prevents firing, regardless of the amount of excitation.</p>
          </section>
          <section>
            <h2>Historical Significance</h2>
            <p>Networks of these neurons could realize logical operations such as AND, OR and NOT. This provided a formal framework for studying neural computation. The network connections and thresholds were fixed, with no learning rule.</p>
          </section>
          <section>
            <h2>Original Paper</h2>
            <p><a href="https://doi.org/10.1007/BF02478259" target="_blank" rel="noopener noreferrer">A Logical Calculus of the Ideas Immanent in Nervous Activity ↗</a></p>
            <p>McCulloch, W. S., &amp; Pitts, W. (1943). <em>Bulletin of Mathematical Biophysics</em>, 5, 115–133.</p>
          </section>
        </div>
    design:
      columns: '1'
---
