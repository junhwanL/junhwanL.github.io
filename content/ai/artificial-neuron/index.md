
---
title: 'Artificial Neuron'
type: landing
url: /ai/foundations/artificial-neuron/
math: true

design:
  spacing: '3rem'

sections:
  - block: markdown
    content:
      title: ''
      text: |-
        <style>
        .mp-detail {
          --mp-accent: #415c52;
          --mp-line: #d3cbb9;
          width: min(46rem, calc(100vw - 3.5rem));
          margin: 0 auto;
          line-height: 1.8;
        }

        html.dark .mp-detail,
        body.dark .mp-detail,
        [data-theme="dark"] .mp-detail,
        [data-color-mode="dark"] .mp-detail {
          --mp-accent: #b9d0c1;
          --mp-line: #535e57;
        }

        .mp-back {
          color: var(--mp-accent);
          font-weight: 600;
          text-decoration: none;
        }

        .mp-header {
          text-align: center;
          padding: 2rem 0;
          margin-bottom: 2rem;
          border-bottom: 1px solid var(--mp-line);
        }

        .mp-header h1 {
          font-size: clamp(2rem, 5vw, 3rem);
          margin-bottom: 0.8rem;
        }

        .mp-year {
          color: var(--mp-accent);
          font-weight: 600;
        }

        .mp-authors {
          font-style: italic;
          opacity: 0.8;
        }

        .mp-detail h2 {
          margin-top: 2.5rem;
          margin-bottom: 1rem;
          font-size: 1.45rem;
        }

        .mp-detail hr {
          border: 0;
          border-top: 1px solid var(--mp-line);
          margin: 2rem 0;
        }

        .mp-detail .katex-display {
          overflow-x: auto;
          overflow-y: hidden;
          padding: 1rem 0;
        }

        .mp-detail a {
          color: var(--mp-accent);
        }

        .mp-excitation {
          color: #57966f;
          font-weight: 600;
        }

        .mp-inhibition {
          color: #bf7777;
          font-weight: 600;
        }

        .mp-diagram {
          width: 100%;
          max-width: 480px;
          margin: 2rem auto;
        }
        </style>

        <div class="mp-detail">

        <a class="mp-back" href="/ai/foundations/">
          ← Foundations of AI
        </a>

        <div class="mp-header">
          <h1>Artificial Neuron</h1>
          <p class="mp-year">1943</p>
          <p class="mp-authors">
            Warren McCulloch and Walter Pitts
          </p>
        </div>

        ## Historical Background

        McCulloch and Pitts sought to explain neural
        activity through mathematical logic. By idealizing
        neurons as binary units, they established a formal
        connection between the nervous system and logical
        computation.

        ---

        ## McCulloch–Pitts Neuron

        A neuron fires when sufficiently many excitatory
        inputs are active and no inhibitory input is active.

        $$
        y(t+1)=
        \begin{cases}
        1, &
        \displaystyle\sum_{i\in E}x_i(t)\geq\theta
        \quad\text{and}\quad
        \displaystyle\sum_{j\in I}x_j(t)=0,\\[6pt]
        0, & \text{otherwise}.
        \end{cases}
        $$

        where

        - $x_i(t)\in\{0,1\}$: Binary input
        - $y(t+1)\in\{0,1\}$: Neuron output
        - $\theta$: Fixed activation threshold
        - $E$: Set of excitatory input indices
        - $I$: Set of inhibitory input indices

        ## Excitation and Inhibition

        <div class="mp-diagram">
        <svg viewBox="0 0 400 250" width="100%"
             xmlns="http://www.w3.org/2000/svg">

          <g fill="none" stroke="#57966f"
             stroke-width="1.8">
            <path d="M60 40 L205 112"/>
            <path d="M60 85 L205 120"/>
            <path d="M60 130 L205 128"/>
            <circle cx="42" cy="40" r="18"/>
            <circle cx="42" cy="85" r="18"/>
            <circle cx="42" cy="130" r="18"/>
          </g>

          <g fill="none" stroke="#bf7777"
             stroke-width="1.8">
            <path d="M60 190 L205 140"
                  stroke-dasharray="5 4"/>
            <path d="M60 235 L205 145"
                  stroke-dasharray="5 4"/>
            <circle cx="42" cy="190" r="18"/>
            <circle cx="42" cy="235" r="18"/>
          </g>

          <g fill="currentColor" text-anchor="middle"
             font-size="14">
            <text x="42" y="45">x₁</text>
            <text x="42" y="90">x₂</text>
            <text x="42" y="135">x₃</text>
            <text x="42" y="195">x₄</text>
            <text x="42" y="240">x₅</text>
          </g>

          <text x="120" y="25" font-size="13"
                fill="#57966f">Excitation (E)</text>
          <text x="120" y="235" font-size="13"
                fill="#bf7777">Inhibition (I)</text>

          <circle cx="247" cy="128" r="44"
                  fill="none" stroke="currentColor"
                  stroke-width="1.5"/>

          <text x="247" y="123" text-anchor="middle"
                fill="currentColor" font-size="14">
            Neuron
          </text>

          <text x="247" y="143" text-anchor="middle"
                fill="currentColor" font-size="16">θ</text>

          <path d="M291 128 L358 128
                   L350 122 M358 128 L350 134"
                stroke="currentColor"
                stroke-width="1.5" fill="none"/>

          <text x="375" y="133" fill="currentColor"
                font-size="16">y</text>

        </svg>
        </div>

        <span class="mp-excitation">Excitation.</span>
        Excitatory inputs contribute toward reaching the
        activation threshold.

        <span class="mp-inhibition">Inhibition.</span>
        Any active inhibitory input prevents the neuron
        from firing, regardless of the amount of excitation.

        ---

        ## Historical Significance

        Networks of these simple neurons could implement
        logical operations, providing a mathematical
        framework for studying neural computation.

        However, their connections and thresholds were
        fixed, with no learning rule.

        ---

        ## Original Paper

        [A Logical Calculus of the Ideas Immanent in Nervous Activity ↗](https://doi.org/10.1007/BF02478259)

        McCulloch, W. S., & Pitts, W. (1943).
        *Bulletin of Mathematical Biophysics*, 5, 115–133.

        </div>
    design:
      columns: '1'
---
