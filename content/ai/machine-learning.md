---
title: 'Machine Learning and Neural Networks'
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
          <a class="ai-back" href="/ai/">← AI History</a>
          <header class="ai-header">
            <h1>Machine Learning and Neural Networks</h1>
            <div class="ai-period">Part II · 1982–2011</div>
            <p class="ai-intro">Backpropagation, statistical learning theory, and the revival of deep networks.</p>
          </header>
          <div class="ai-events">
            <article class="ai-event">
              <div class="ai-year">1982</div>
              <div>
                <h2>Hopfield Network</h2>
                <div class="ai-authors">John Hopfield</div>
                <p>Introduced energy-based recurrent networks for associative memory.</p>
                <a class="ai-paper" href="https://doi.org/10.1073/pnas.79.8.2554" target="_blank" rel="noopener noreferrer">Neural Networks and Physical Systems with Emergent Collective Computational Abilities ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">1986</div>
              <div>
                <h2>Backpropagation</h2>
                <div class="ai-authors">David Rumelhart, Geoffrey Hinton, and Ronald Williams</div>
                <p>Popularized gradient-based learning in multilayer neural networks.</p>
                <a class="ai-paper" href="https://doi.org/10.1038/323533a0" target="_blank" rel="noopener noreferrer">Learning Representations by Back-Propagating Errors ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">1989</div>
              <div>
                <h2>Universal Approximation Theorem</h2>
                <div class="ai-authors">George Cybenko</div>
                <p>Established conditions under which feedforward networks approximate continuous functions on compact domains.</p>
                <a class="ai-paper" href="https://doi.org/10.1007/BF02551274" target="_blank" rel="noopener noreferrer">Approximation by Superpositions of a Sigmoidal Function ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">1995</div>
              <div>
                <h2>Support Vector Machine (SVM)</h2>
                <div class="ai-authors">Corinna Cortes and Vladimir Vapnik</div>
                <p>Developed a maximum-margin approach to classification grounded in statistical learning theory.</p>
                <a class="ai-paper" href="https://doi.org/10.1007/BF00994018" target="_blank" rel="noopener noreferrer">Support-Vector Networks ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">1997</div>
              <div>
                <h2>Long Short-Term Memory (LSTM)</h2>
                <div class="ai-authors">Sepp Hochreiter and Jürgen Schmidhuber</div>
                <p>Designed a recurrent architecture for learning long-term dependencies.</p>
                <a class="ai-paper" href="https://doi.org/10.1162/neco.1997.9.8.1735" target="_blank" rel="noopener noreferrer">Long Short-Term Memory ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">1997</div>
              <div>
                <h2>Deep Blue</h2>
                <div class="ai-authors">IBM</div>
                <p>Defeated world chess champion Garry Kasparov, demonstrating the power of specialized search.</p>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">1998</div>
              <div>
                <h2>LeNet-5</h2>
                <div class="ai-authors">Yann LeCun et al.</div>
                <p>Demonstrated convolutional neural networks for document and handwritten character recognition.</p>
                <a class="ai-paper" href="https://doi.org/10.1109/5.726791" target="_blank" rel="noopener noreferrer">Gradient-Based Learning Applied to Document Recognition ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">2001</div>
              <div>
                <h2>Random Forest</h2>
                <div class="ai-authors">Leo Breiman</div>
                <p>Combined randomized decision trees into an ensemble for prediction.</p>
                <a class="ai-paper" href="https://doi.org/10.1023/A:1010933404324" target="_blank" rel="noopener noreferrer">Random Forests ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">2006</div>
              <div>
                <h2>Deep Belief Networks</h2>
                <div class="ai-authors">Geoffrey Hinton, Simon Osindero, and Yee-Whye Teh</div>
                <p>Proposed layer-wise learning that helped revive deep learning research.</p>
                <a class="ai-paper" href="https://doi.org/10.1162/neco.2006.18.7.1527" target="_blank" rel="noopener noreferrer">A Fast Learning Algorithm for Deep Belief Nets ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">2009</div>
              <div>
                <h2>ImageNet</h2>
                <div class="ai-authors">Jia Deng et al.</div>
                <p>Introduced a large-scale image dataset for visual recognition research.</p>
                <a class="ai-paper" href="https://doi.org/10.1109/CVPR.2009.5206848" target="_blank" rel="noopener noreferrer">ImageNet: A Large-Scale Hierarchical Image Database ↗</a>
              </div>
            </article>
          </div>
          <nav class="ai-nav" aria-label="AI history navigation">
            <a href="/ai/foundations/">← Part I</a>
            <a href="/ai/">All eras</a>
            <a href="/ai/deep-learning/">Part III →</a>
          </nav>
        </div>
    design:
      columns: '1'
---
