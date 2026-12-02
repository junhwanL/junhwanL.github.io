---
title: 'Artificial Intelligence'
type: landing
design:
  spacing: '3rem'
sections:
  - block: markdown
    content:
      title: ''
      text: |-
        <style>
        .ai-history {
          --ai-title: #232b25;
          --ai-text: #3d433b;
          --ai-muted: #555c51;
          --ai-accent: #415c52;
          --ai-card: #faf6ec;
          --ai-hover: #eef0e3;
          --ai-border: #d3cbb9;
          --ai-line: #a1ad9e;
          --ai-node: #e3e8dc;
          width: min(46rem, calc(100vw - 3.5rem));
          max-width: 100%;
          margin: 0 auto;
          color: var(--ai-text);
          font-family: inherit;
          line-height: 1.65;
        }
        html.dark .ai-history, body.dark .ai-history,
        [data-theme="dark"] .ai-history, [data-color-mode="dark"] .ai-history {
          --ai-title: #f7f3e9;
          --ai-text: #e5e4da;
          --ai-muted: #c3c9bd;
          --ai-accent: #b9d4c1;
          --ai-card: #282f2b;
          --ai-hover: #333f36;
          --ai-border: #4d5a50;
          --ai-line: #697f70;
          --ai-node: #34463a;
        }
        .ai-history, .ai-history * { box-sizing: border-box; }
        .ai-history .ai-header { text-align: center; margin: 0 0 2.4rem; }
        .ai-history .ai-header h1 {
          color: var(--ai-title) !important;
          font-size: clamp(1.75rem, 4.5vw, 2.25rem);
          font-weight: 700; line-height: 1.25; margin: 0 0 .65rem;
          text-wrap: balance;
        }
        .ai-history .ai-intro { color: var(--ai-muted); font-size: 1rem; margin: 0 auto; max-width: 39rem; }
        .ai-history .ai-timeline { position: relative; display: grid; gap: 1rem; }
        .ai-history .ai-timeline::before { content: ""; position: absolute; left: 1.1rem; top: 1.3rem; bottom: 1.3rem; width: 1px; background: var(--ai-line); }
        .ai-history .ai-entry { position: relative; display: grid; grid-template-columns: 2.2rem minmax(0,1fr); gap: .95rem; align-items: start; }
        .ai-history .ai-node { position: relative; z-index: 1; margin-top: 1rem; width: 2.2rem; height: 2.2rem; display: grid; place-items: center; border-radius: 50%; border: 1px solid var(--ai-line); background: var(--ai-node); color: var(--ai-accent); font-size: .82rem; font-weight: 700; }
        .ai-history a.ai-card { display: block; min-width: 0; padding: 1.15rem 1.25rem; border: 1px solid var(--ai-border); border-radius: .5rem; background: var(--ai-card); color: var(--ai-text) !important; text-decoration: none !important; transition: background .18s ease, border-color .18s ease, transform .18s ease; }
        .ai-history a.ai-card:hover, .ai-history a.ai-card:focus-visible { background: var(--ai-hover); border-color: var(--ai-accent); transform: translateX(2px); }
        .ai-history a:focus-visible { outline: 2px solid var(--ai-accent); outline-offset: 4px; }
        .ai-history .ai-card-top { display: flex; align-items: center; justify-content: space-between; gap: .75rem; }
        .ai-history .ai-period { color: var(--ai-accent); font-size: .86rem; font-weight: 700; letter-spacing: .02em; margin: 0 0 .35rem; }
        .ai-history .ai-card h2, .ai-history .ai-event h2 { color: var(--ai-title) !important; font-weight: 700; font-size: 1.17rem; line-height: 1.4; margin: 0 0 .4rem; }
        .ai-history .ai-card p { color: var(--ai-muted); font-size: .94rem; line-height: 1.6; margin: 0; }
        .ai-history .ai-arrow { color: var(--ai-accent); font-size: 1.6rem; line-height: 1; flex-shrink: 0; }
        .ai-history .ai-back { display: inline-block; margin: 0 0 1.4rem; }
        .ai-history a.ai-back, .ai-history a.ai-paper, .ai-history .ai-nav a { color: var(--ai-accent) !important; text-decoration: none; font-weight: 600; }
        .ai-history a.ai-back:hover, .ai-history a.ai-paper:hover, .ai-history .ai-nav a:hover { text-decoration: underline; text-underline-offset: .18em; }
        .ai-history .ai-event { display: grid; grid-template-columns: 6.4rem minmax(0,1fr); gap: 1rem; padding: 1.25rem 0; border-bottom: 1px solid var(--ai-border); }
        .ai-history .ai-event:first-child { border-top: 1px solid var(--ai-border); }
        .ai-history .ai-year { color: var(--ai-accent); font-size: 1.02rem; font-weight: 700; line-height: 1.4; padding-top: .12rem; overflow-wrap: anywhere; }
        .ai-history .ai-authors { color: var(--ai-muted); font-size: .9rem; font-style: italic; margin: 0 0 .55rem; }
        .ai-history .ai-event p { color: var(--ai-text); font-size: .98rem; margin: 0 0 .55rem; }
        .ai-history a.ai-paper { font-size: .87rem; line-height: 1.55; display: inline-block; overflow-wrap: anywhere; }
        .ai-history .ai-nav { display: flex; justify-content: center; flex-wrap: wrap; gap: .8rem 1.4rem; margin: 1.8rem 0 0; font-size: .9rem; }
        @media (max-width: 520px) {
          .ai-history { width: min(46rem, calc(100vw - 3rem)); }
          .ai-history .ai-entry { grid-template-columns: 1.9rem minmax(0,1fr); gap: .6rem; }
          .ai-history .ai-timeline::before { left: .95rem; }
          .ai-history .ai-node { width: 1.9rem; height: 1.9rem; font-size: .76rem; }
          .ai-history a.ai-card { padding: .9rem; }
          .ai-history .ai-card h2, .ai-history .ai-event h2 { font-size: 1.05rem; }
          .ai-history .ai-event { grid-template-columns: 1fr; gap: .35rem; }
        }
        @media (prefers-reduced-motion: reduce) {
          .ai-history a.ai-card { transition: none; }
          .ai-history a.ai-card:hover, .ai-history a.ai-card:focus-visible { transform: none; }
        }
        </style>

        <div class="ai-history">
          <header class="ai-header">
            <h1>The Evolution of Artificial Intelligence</h1>
            <p class="ai-intro">A historical journey through the ideas, algorithms, and discoveries that shaped artificial intelligence.</p>
          </header>
          <div class="ai-timeline">
            <div class="ai-entry">
              <span class="ai-node" aria-hidden="true">I</span>
              <a class="ai-card" href="/ai/foundations/">
                <div class="ai-period">1943–1980</div>
                <div class="ai-card-top">
                  <h2>Foundations of AI</h2>
                  <span class="ai-arrow" aria-hidden="true">›</span>
                </div>
                <p>Artificial neurons, symbolic AI, and the first trainable neural networks.</p>
              </a>
            </div>
            <div class="ai-entry">
              <span class="ai-node" aria-hidden="true">II</span>
              <a class="ai-card" href="/ai/machine-learning/">
                <div class="ai-period">1982–2011</div>
                <div class="ai-card-top">
                  <h2>Machine Learning and Neural Networks</h2>
                  <span class="ai-arrow" aria-hidden="true">›</span>
                </div>
                <p>Backpropagation, statistical learning theory, and the revival of deep networks.</p>
              </a>
            </div>
            <div class="ai-entry">
              <span class="ai-node" aria-hidden="true">III</span>
              <a class="ai-card" href="/ai/deep-learning/">
                <div class="ai-period">2012–2017</div>
                <div class="ai-card-top">
                  <h2>The Deep Learning Revolution</h2>
                  <span class="ai-arrow" aria-hidden="true">›</span>
                </div>
                <p>AlexNet, generative networks, reinforcement learning, and the Transformer.</p>
              </a>
            </div>
            <div class="ai-entry">
              <span class="ai-node" aria-hidden="true">IV</span>
              <a class="ai-card" href="/ai/foundation-models/">
                <div class="ai-period">2018–2023</div>
                <div class="ai-card-top">
                  <h2>Foundation Models and Generative AI</h2>
                  <span class="ai-arrow" aria-hidden="true">›</span>
                </div>
                <p>Large language models, diffusion models, and multimodal representation learning.</p>
              </a>
            </div>
            <div class="ai-entry">
              <span class="ai-node" aria-hidden="true">V</span>
              <a class="ai-card" href="/ai/reasoning/">
                <div class="ai-period">2024–Present</div>
                <div class="ai-card-top">
                  <h2>Reasoning and Agentic AI</h2>
                  <span class="ai-arrow" aria-hidden="true">›</span>
                </div>
                <p>Inference-time scaling, reasoning models, and tool-using AI systems.</p>
              </a>
            </div>
          </div>
        </div>
    design:
      columns: '1'
---
