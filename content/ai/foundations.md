
---
title: 'Foundations of AI'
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

        .ai-history, .ai-history * {
          box-sizing: border-box;
        }

        .ai-history .ai-header {
          text-align: center;
          margin: 0 0 2.4rem;
        }

        .ai-history .ai-header h1 {
          color: var(--ai-title) !important;
          font-size: clamp(1.75rem, 4.5vw, 2.25rem);
          font-weight: 700;
          line-height: 1.25;
          margin: 0 0 .65rem;
          text-wrap: balance;
        }

        .ai-history .ai-intro {
          color: var(--ai-muted);
          font-size: 1rem;
          margin: 0 auto;
          max-width: 39rem;
        }

        .ai-history .ai-timeline {
          position: relative;
          display: grid;
          gap: 1rem;
        }

        .ai-history .ai-timeline::before {
          content: "";
          position: absolute;
          left: 1.1rem;
          top: 1.3rem;
          bottom: 1.3rem;
          width: 1px;
          background: var(--ai-line);
        }

        .ai-history .ai-entry {
          position: relative;
          display: grid;
          grid-template-columns: 2.2rem minmax(0,1fr);
          gap: .95rem;
          align-items: start;
        }

        .ai-history .ai-node {
          position: relative;
          z-index: 1;
          margin-top: 1rem;
          width: 2.2rem;
          height: 2.2rem;
          display: grid;
          place-items: center;
          border-radius: 50%;
          border: 1px solid var(--ai-line);
          background: var(--ai-node);
          color: var(--ai-accent);
          font-size: .82rem;
          font-weight: 700;
        }

        .ai-history a.ai-card {
          display: block;
          min-width: 0;
          padding: 1.15rem 1.25rem;
          border: 1px solid var(--ai-border);
          border-radius: .5rem;
          background: var(--ai-card);
          color: var(--ai-text) !important;
          text-decoration: none !important;
          transition: background .18s ease, border-color .18s ease, transform .18s ease;
        }

        .ai-history a.ai-card:hover,
        .ai-history a.ai-card:focus-visible {
          background: var(--ai-hover);
          border-color: var(--ai-accent);
          transform: translateX(2px);
        }

        .ai-history a:focus-visible {
          outline: 2px solid var(--ai-accent);
          outline-offset: 4px;
        }

        .ai-history .ai-card-top {
          display: flex;
          align-items: center;
          justify-content: space-between;
          gap: .75rem;
        }

        .ai-history .ai-period {
          color: var(--ai-accent);
          font-size: .86rem;
          font-weight: 700;
          letter-spacing: .02em;
          margin: 0 0 .35rem;
        }

        .ai-history .ai-card h2,
        .ai-history .ai-event h2 {
          color: var(--ai-title) !important;
          font-weight: 700;
          font-size: 1.17rem;
          line-height: 1.4;
          margin: 0 0 .4rem;
        }

        .ai-history .ai-card p {
          color: var(--ai-muted);
          font-size: .94rem;
          line-height: 1.6;
          margin: 0;
        }

        .ai-history .ai-arrow {
          color: var(--ai-accent);
          font-size: 1.6rem;
          line-height: 1;
          flex-shrink: 0;
        }

        .ai-history .ai-back {
          display: inline-block;
          margin: 0 0 1.4rem;
        }

        .ai-history a.ai-back,
        .ai-history a.ai-paper,
        .ai-history .ai-nav a {
          color: var(--ai-accent) !important;
          text-decoration: none;
          font-weight: 600;
        }

        .ai-history a.ai-back:hover,
        .ai-history a.ai-paper:hover,
        .ai-history .ai-nav a:hover {
          text-decoration: underline;
          text-underline-offset: .18em;
        }

        .ai-history .ai-event {
          display: grid;
          grid-template-columns: 6.4rem minmax(0,1fr);
          gap: 1rem;
          padding: 1.25rem 0;
          border-bottom: 1px solid var(--ai-border);
        }

        .ai-history .ai-event:first-child {
          border-top: 1px solid var(--ai-border);
        }

        .ai-history .ai-year {
          color: var(--ai-accent);
          font-size: 1.02rem;
          font-weight: 700;
          line-height: 1.4;
          padding-top: .12rem;
          overflow-wrap: anywhere;
        }

        .ai-history .ai-authors {
          color: var(--ai-muted);
          font-size: .9rem;
          font-style: italic;
          margin: 0 0 .55rem;
        }

        .ai-history .ai-event p {
          color: var(--ai-text);
          font-size: .98rem;
          margin: 0 0 .55rem;
        }

        .ai-history a.ai-paper {
          font-size: .87rem;
          line-height: 1.55;
          display: inline-block;
          overflow-wrap: anywhere;
        }

        .ai-history .ai-nav {
          display: flex;
          justify-content: center;
          flex-wrap: wrap;
          gap: .8rem 1.4rem;
          margin: 1.8rem 0 0;
          font-size: .9rem;
        }

        .ai-history .ai-clickable {
          position: relative;
          isolation: isolate;
          cursor: pointer;
          transition: background-color .18s ease;
        }

        .ai-history .ai-clickable:hover,
        .ai-history .ai-clickable:focus-within {
          background-color: var(--ai-hover);
        }

        .ai-history a.ai-detail-link {
          color: var(--ai-title) !important;
          text-decoration: none !important;
        }

        .ai-history a.ai-detail-link::after {
          content: "";
          position: absolute;
          inset: 0;
          z-index: 1;
        }

        .ai-history .ai-clickable a.ai-paper {
          position: relative;
          z-index: 2;
        }

        .ai-history .ai-clickable:hover a.ai-detail-link,
        .ai-history a.ai-detail-link:focus-visible {
          color: var(--ai-accent) !important;
        }

        @media (max-width: 520px) {
          .ai-history {
            width: min(46rem, calc(100vw - 3rem));
          }

          .ai-history .ai-entry {
            grid-template-columns: 1.9rem minmax(0,1fr);
            gap: .6rem;
          }

          .ai-history .ai-timeline::before {
            left: .95rem;
          }

          .ai-history .ai-node {
            width: 1.9rem;
            height: 1.9rem;
            font-size: .76rem;
          }

          .ai-history a.ai-card {
            padding: .9rem;
          }

          .ai-history .ai-card h2,
          .ai-history .ai-event h2 {
            font-size: 1.05rem;
          }

          .ai-history .ai-event {
            grid-template-columns: 1fr;
            gap: .35rem;
          }
        }

        @media (prefers-reduced-motion: reduce) {
          .ai-history a.ai-card,
          .ai-history .ai-clickable {
            transition: none;
          }

          .ai-history a.ai-card:hover,
          .ai-history a.ai-card:focus-visible {
            transform: none;
          }
        }
        </style>

        <div class="ai-history">

          <a class="ai-back" href="/ai/">← AI History</a>

          <header class="ai-header">
            <h1>Foundations of AI</h1>
            <div class="ai-period">Part I · 1943–1980</div>
            <p class="ai-intro">Artificial neurons, symbolic AI, and the first trainable neural networks.</p>
          </header>

          <div class="ai-events">

            <article class="ai-event ai-clickable">
              <div class="ai-year">1943</div>
              <div>
                <h2>
                  <a class="ai-detail-link" href="/ai/foundations/artificial-neuron/">Artificial Neuron</a>
                </h2>
                <div class="ai-authors">Warren McCulloch and Walter Pitts</div>
                <p>Presented a mathematical model of neural activity, laying foundations for artificial neural networks.</p>
                <a class="ai-paper" href="https://doi.org/10.1007/BF02478259" target="_blank" rel="noopener noreferrer">A Logical Calculus of the Ideas Immanent in Nervous Activity ↗</a>
              </div>
            </article>

            <article class="ai-event">
              <div class="ai-year">1950</div>
              <div>
                <h2>The Turing Test</h2>
                <div class="ai-authors">Alan Turing</div>
                <p>Proposed the imitation game as a way to evaluate machine intelligence.</p>
                <a class="ai-paper" href="https://doi.org/10.1093/mind/LIX.236.433" target="_blank" rel="noopener noreferrer">Computing Machinery and Intelligence ↗</a>
              </div>
            </article>

            <article class="ai-event">
              <div class="ai-year">1956</div>
              <div>
                <h2>Dartmouth Conference</h2>
                <div class="ai-authors">John McCarthy, Marvin Minsky, Nathaniel Rochester, and Claude Shannon</div>
                <p>Helped establish artificial intelligence as a distinct research field.</p>
                <a class="ai-paper" href="https://www-formal.stanford.edu/jmc/history/dartmouth/dartmouth.html" target="_blank" rel="noopener noreferrer">Dartmouth Proposal (1955) ↗</a>
              </div>
            </article>

            <article class="ai-event">
              <div class="ai-year">1958</div>
              <div>
                <h2>Perceptron</h2>
                <div class="ai-authors">Frank Rosenblatt</div>
                <p>Developed an early trainable neural network for pattern recognition.</p>
                <a class="ai-paper" href="https://doi.org/10.1037/h0042519" target="_blank" rel="noopener noreferrer">The Perceptron ↗</a>
              </div>
            </article>

            <article class="ai-event">
              <div class="ai-year">1966</div>
              <div>
                <h2>ELIZA</h2>
                <div class="ai-authors">Joseph Weizenbaum</div>
                <p>Demonstrated rule-based natural-language conversation.</p>
                <a class="ai-paper" href="https://doi.org/10.1145/365153.365168" target="_blank" rel="noopener noreferrer">ELIZA ↗</a>
              </div>
            </article>

            <article class="ai-event">
              <div class="ai-year">1970s</div>
              <div>
                <h2>First AI Winter</h2>
                <p>Disappointing results and practical limitations contributed to declining funding and expectations.</p>
              </div>
            </article>

            <article class="ai-event">
              <div class="ai-year">1980</div>
              <div>
                <h2>Expert Systems</h2>
                <p>Rule-based systems applying expert knowledge gained commercial attention.</p>
              </div>
            </article>

          </div>

          <nav class="ai-nav" aria-label="AI history navigation">
            <a href="/ai/">All eras</a>
            <a href="/ai/machine-learning/">Part II →</a>
          </nav>

        </div>
    design:
      columns: '1'
---
