---
title: 'Foundation Models and Generative AI'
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
            <h1>Foundation Models and Generative AI</h1>
            <div class="ai-period">Part IV · 2018–2023</div>
            <p class="ai-intro">Large language models, diffusion models, and multimodal representation learning.</p>
          </header>
          <div class="ai-events">
            <article class="ai-event">
              <div class="ai-year">2018</div>
              <div>
                <h2>GPT-1</h2>
                <div class="ai-authors">OpenAI</div>
                <p>Demonstrated generative pre-training followed by task-specific fine-tuning.</p>
                <a class="ai-paper" href="https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf" target="_blank" rel="noopener noreferrer">Improving Language Understanding by Generative Pre-Training ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">2018</div>
              <div>
                <h2>BERT</h2>
                <div class="ai-authors">Jacob Devlin et al.</div>
                <p>Introduced bidirectional Transformer pre-training for language understanding.</p>
                <a class="ai-paper" href="https://arxiv.org/abs/1810.04805" target="_blank" rel="noopener noreferrer">BERT ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">2019</div>
              <div>
                <h2>GPT-2</h2>
                <div class="ai-authors">OpenAI</div>
                <p>Demonstrated general language generation and zero-shot task capabilities through scaling.</p>
                <a class="ai-paper" href="https://openai.com/index/better-language-models/" target="_blank" rel="noopener noreferrer">Language Models are Unsupervised Multitask Learners (release) ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">2020</div>
              <div>
                <h2>GPT-3</h2>
                <div class="ai-authors">Tom Brown et al.</div>
                <p>Demonstrated few-shot in-context learning in large autoregressive language models.</p>
                <a class="ai-paper" href="https://arxiv.org/abs/2005.14165" target="_blank" rel="noopener noreferrer">Language Models are Few-Shot Learners ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">2020</div>
              <div>
                <h2>Denoising Diffusion Probabilistic Models (DDPM)</h2>
                <div class="ai-authors">Jonathan Ho, Ajay Jain, and Pieter Abbeel</div>
                <p>Learned to reverse gradual noise addition for high-quality generative modeling.</p>
                <a class="ai-paper" href="https://arxiv.org/abs/2006.11239" target="_blank" rel="noopener noreferrer">Denoising Diffusion Probabilistic Models ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">2020</div>
              <div>
                <h2>Neural Radiance Fields (NeRF)</h2>
                <div class="ai-authors">Ben Mildenhall et al.</div>
                <p>Introduced continuous neural scene representations for novel view synthesis.</p>
                <a class="ai-paper" href="https://arxiv.org/abs/2003.08934" target="_blank" rel="noopener noreferrer">NeRF: Representing Scenes as Neural Radiance Fields for View Synthesis ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">2021</div>
              <div>
                <h2>AlphaFold 2</h2>
                <div class="ai-authors">Google DeepMind</div>
                <p>Achieved a breakthrough in protein structure prediction.</p>
                <a class="ai-paper" href="https://doi.org/10.1038/s41586-021-03819-2" target="_blank" rel="noopener noreferrer">Highly Accurate Protein Structure Prediction with AlphaFold ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">2021</div>
              <div>
                <h2>CLIP</h2>
                <div class="ai-authors">OpenAI</div>
                <p>Learned joint image and language representations through contrastive learning.</p>
                <a class="ai-paper" href="https://arxiv.org/abs/2103.00020" target="_blank" rel="noopener noreferrer">Learning Transferable Visual Models From Natural Language Supervision ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">2022</div>
              <div>
                <h2>Stable Diffusion</h2>
                <p>Popularized text-to-image generation through diffusion in a compressed latent space.</p>
                <a class="ai-paper" href="https://arxiv.org/abs/2112.10752" target="_blank" rel="noopener noreferrer">Foundational paper: High-Resolution Image Synthesis with Latent Diffusion Models (2021) ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">2022</div>
              <div>
                <h2>Chain-of-Thought Prompting</h2>
                <div class="ai-authors">Jason Wei et al.</div>
                <p>Demonstrated that intermediate reasoning steps can improve problem-solving performance.</p>
                <a class="ai-paper" href="https://arxiv.org/abs/2201.11903" target="_blank" rel="noopener noreferrer">Chain-of-Thought Prompting Elicits Reasoning in Large Language Models ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">2022</div>
              <div>
                <h2>ChatGPT</h2>
                <div class="ai-authors">OpenAI</div>
                <p>Popularized conversational AI and instruction following through human-feedback alignment.</p>
                <a class="ai-paper" href="https://openai.com/index/chatgpt/" target="_blank" rel="noopener noreferrer">Official release ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">2023</div>
              <div>
                <h2>GPT-4</h2>
                <div class="ai-authors">OpenAI</div>
                <p>Advanced multimodal language modeling and performance on diverse tasks.</p>
                <a class="ai-paper" href="https://arxiv.org/abs/2303.08774" target="_blank" rel="noopener noreferrer">GPT-4 Technical Report ↗</a>
              </div>
            </article>
            <article class="ai-event">
              <div class="ai-year">2023</div>
              <div>
                <h2>LLaMA</h2>
                <div class="ai-authors">Meta AI</div>
                <p>Accelerated research on efficient open-weight language models.</p>
                <a class="ai-paper" href="https://arxiv.org/abs/2302.13971" target="_blank" rel="noopener noreferrer">LLaMA: Open and Efficient Foundation Language Models ↗</a>
              </div>
            </article>
          </div>
          <nav class="ai-nav" aria-label="AI history navigation">
            <a href="/ai/deep-learning/">← Part III</a>
            <a href="/ai/">All eras</a>
            <a href="/ai/reasoning/">Part V →</a>
          </nav>
        </div>
    design:
      columns: '1'
---
