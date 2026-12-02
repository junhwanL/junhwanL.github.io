---
title: 'The Deep Learning Revolution'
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
            <h1>The Deep Learning Revolution</h1>
            <div class="ai-period">Part III · 2012–2017</div>
            <p class="ai-intro">AlexNet, generative networks, reinforcement learning, and the Transformer.</p>
          </header>
          <div class="ai-events">
            <article class="ai-event">
              <div class="ai-year">2012</div>
              <div>
                <h2>AlexNet</h2>
                <div class="ai-authors">Alex Krizhevsky, Ilya Sutskever, and Geoffrey Hinton</div>
                <p>Achieved a major image classification breakthrough using GPU-trained deep convolutional networks.</p>
                <a class="ai-paper" href="https://proceedings.neurips.cc/paper_files/paper/2012/hash/c399862d3b9d6b76c8436e924a68c45b-Abstract.html" target="_blank" rel="noopener noreferrer">ImageNet Classification with Deep Convolutional Neural Networks (2012) ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">2013</div>
              <div>
                <h2>Word2Vec</h2>
                <div class="ai-authors">Tomas Mikolov et al.</div>
                <p>Introduced efficient methods for learning dense word representations.</p>
                <a class="ai-paper" href="https://arxiv.org/abs/1301.3781" target="_blank" rel="noopener noreferrer">Efficient Estimation of Word Representations in Vector Space ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">2013</div>
              <div>
                <h2>Variational Autoencoder (VAE)</h2>
                <div class="ai-authors">Diederik Kingma and Max Welling</div>
                <p>Combined neural generative models with variational inference and reparameterized gradients.</p>
                <a class="ai-paper" href="https://arxiv.org/abs/1312.6114" target="_blank" rel="noopener noreferrer">Auto-Encoding Variational Bayes ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">2014</div>
              <div>
                <h2>Generative Adversarial Networks (GANs)</h2>
                <div class="ai-authors">Ian Goodfellow et al.</div>
                <p>Introduced adversarial training between a generator and a discriminator.</p>
                <a class="ai-paper" href="https://arxiv.org/abs/1406.2661" target="_blank" rel="noopener noreferrer">Generative Adversarial Networks ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">2014</div>
              <div>
                <h2>Attention Mechanism</h2>
                <div class="ai-authors">Dzmitry Bahdanau, Kyunghyun Cho, and Yoshua Bengio</div>
                <p>Introduced learnable alignment for neural machine translation.</p>
                <a class="ai-paper" href="https://arxiv.org/abs/1409.0473" target="_blank" rel="noopener noreferrer">Neural Machine Translation by Jointly Learning to Align and Translate ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">2015</div>
              <div>
                <h2>ResNet</h2>
                <div class="ai-authors">Kaiming He et al.</div>
                <p>Used residual connections to facilitate training of very deep networks.</p>
                <a class="ai-paper" href="https://arxiv.org/abs/1512.03385" target="_blank" rel="noopener noreferrer">Deep Residual Learning for Image Recognition ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">2015</div>
              <div>
                <h2>Deep Q-Network (DQN)</h2>
                <div class="ai-authors">Volodymyr Mnih et al.</div>
                <p>Combined deep neural networks with Q-learning for Atari game control.</p>
                <a class="ai-paper" href="https://doi.org/10.1038/nature14236" target="_blank" rel="noopener noreferrer">Human-Level Control through Deep Reinforcement Learning ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">2015</div>
              <div>
                <h2>YOLO</h2>
                <div class="ai-authors">Joseph Redmon et al.</div>
                <p>Formulated object detection as a unified regression problem for real-time recognition.</p>
                <a class="ai-paper" href="https://arxiv.org/abs/1506.02640" target="_blank" rel="noopener noreferrer">You Only Look Once ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">2016</div>
              <div>
                <h2>AlphaGo</h2>
                <div class="ai-authors">Google DeepMind</div>
                <p>Combined deep networks, reinforcement learning, and tree search to achieve superhuman Go performance.</p>
                <a class="ai-paper" href="https://doi.org/10.1038/nature16961" target="_blank" rel="noopener noreferrer">Mastering the Game of Go with Deep Neural Networks and Tree Search ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">2017</div>
              <div>
                <h2>Transformer</h2>
                <div class="ai-authors">Ashish Vaswani et al.</div>
                <p>Introduced an attention-based sequence architecture without recurrence or convolution.</p>
                <a class="ai-paper" href="https://arxiv.org/abs/1706.03762" target="_blank" rel="noopener noreferrer">Attention Is All You Need ↗</a>
              </div>
            </article>
          </div>
          <nav class="ai-nav" aria-label="AI history navigation">
            <a href="/ai/machine-learning/">← Part II</a>
            <a href="/ai/">All eras</a>
            <a href="/ai/foundation-models/">Part IV →</a>
          </nav>
        </div>
    design:
      columns: '1'
---
