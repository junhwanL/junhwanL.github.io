---
title: 'Dartmouth Conference'
type: landing
url: /ai/foundations/dartmouth-conference/
design:
  spacing: '3rem'
sections:
  - block: markdown
    content:
      title: ''
      text: |-
        <style>
        .dc-detail { --dc-title: #232b25; --dc-text: #3d433b; --dc-muted: #555c51; --dc-accent: #415c52; --dc-line: #d3cbb9; --dc-card: #faf6ec; width: min(46rem, calc(100vw - 3.5rem)); max-width: 100%; margin: 0 auto; color: var(--dc-text); line-height: 1.7; font-family: inherit; }
        html.dark .dc-detail, body.dark .dc-detail, [data-theme="dark"] .dc-detail, [data-color-mode="dark"] .dc-detail { --dc-title: #f7f3e9; --dc-text: #e5e4da; --dc-muted: #c3c9bd; --dc-accent: #b9d4c1; --dc-line: #4d5a50; --dc-card: #282f2b; }
        .dc-detail, .dc-detail * { box-sizing: border-box; }
        .dc-detail a { color: var(--dc-accent) !important; font-weight: 600; text-decoration: none; overflow-wrap: anywhere; }
        .dc-detail a:hover { text-decoration: underline; text-underline-offset: .18em; }
        .dc-detail a:focus-visible { outline: 2px solid var(--dc-accent); outline-offset: 4px; }
        .dc-detail .dc-header { text-align: center; margin: 1.5rem 0 2rem; padding-bottom: 1.5rem; border-bottom: 1px solid var(--dc-line); }
        .dc-detail h1 { color: var(--dc-title) !important; font-size: clamp(1.75rem, 4.5vw, 2.25rem); margin: 0 0 .65rem; }
        .dc-detail h2 { color: var(--dc-title) !important; font-size: 1.35rem; margin: 0 0 .75rem; }
        .dc-detail h3 { color: var(--dc-title) !important; font-size: 1.02rem; margin: 0 0 .2rem; }
        .dc-detail p { margin: 0 0 .8rem; color: var(--dc-text); }
        .dc-detail .dc-year { color: var(--dc-accent); font-weight: 700; }
        .dc-detail .dc-authors { color: var(--dc-muted); font-style: italic; }
        .dc-detail section { padding: 0 0 1.5rem; margin: 0 0 1.5rem; border-bottom: 1px solid var(--dc-line); }
        .dc-detail section:last-child { border-bottom: 0; }
        .dc-detail .dc-hypothesis { border-left: 3px solid var(--dc-accent); padding: .85rem 1rem; background: var(--dc-card); border-radius: 0 .5rem .5rem 0; margin: .95rem 0 0; }
        .dc-detail .dc-hypothesis p { margin: 0; }
        .dc-detail .dc-topics { list-style: none; counter-reset: topic; margin: 1rem 0 0; padding: 0; display: grid; gap: .6rem; }
        .dc-detail .dc-topics li { counter-increment: topic; display: grid; grid-template-columns: 2rem minmax(0,1fr); gap: .8rem; border: 1px solid var(--dc-line); border-radius: .5rem; padding: .8rem .9rem; background: var(--dc-card); }
        .dc-detail .dc-topics li::before { content: counter(topic, decimal-leading-zero); color: var(--dc-accent); font-weight: 700; font-size: .85rem; padding-top: .12rem; }
        .dc-detail .dc-topics p { margin: 0; font-size: .95rem; }
        .dc-detail .dc-note { color: var(--dc-muted); font-size: .88rem; margin: .9rem 0 0; }
        .dc-detail .dc-timeline { margin: 1rem 0; padding: 0; }
        .dc-detail .dc-timeline > div { display: grid; grid-template-columns: 4.1rem minmax(0,1fr); gap: .75rem; padding: .6rem 0; border-bottom: 1px solid var(--dc-line); }
        .dc-detail .dc-timeline > div:last-child { border: 0; }
        .dc-detail .dc-timeline dt { color: var(--dc-accent); font-weight: 700; }
        .dc-detail .dc-timeline dd { margin: 0; }
        @media (max-width: 520px) { .dc-detail { width: min(46rem, calc(100vw - 3rem)); } .dc-detail .dc-topics li { padding: .7rem; gap: .5rem; } }
        </style>
        <div class="dc-detail">
          <a href="/ai/foundations/">← Foundations of AI</a>
          <header class="dc-header">
            <h1>Dartmouth Conference</h1>
            <p class="dc-year">1956</p>
            <p class="dc-authors">John McCarthy, Marvin Minsky, Nathaniel Rochester, and Claude Shannon</p>
          </header>
          <section>
            <h2>Historical Background</h2>
            <p>In August 1955, four researchers proposed a summer research project at Dartmouth College to explore how intelligence could be realized in machines. The workshop took place in 1956 and helped establish artificial intelligence as a distinct field of research.</p>
            <div class="dc-hypothesis">
              <p><strong>Central conjecture.</strong> Learning and other aspects of intelligence might be described precisely enough to enable their simulation by machines.</p>
            </div>
          </section>
          <section>
            <h2>Research Agenda</h2>
            <p>The 1955 proposal outlined seven research directions. The following summaries describe the goals in modern terminology.</p>
            <ol class="dc-topics">
              <li><div><h3>Automatic Computers</h3><p>Investigate how digital computers can simulate intelligent processes through suitable programs.</p></div></li>
              <li><div><h3>Language and Reasoning</h3><p>Explore how computers might manipulate language, reason through rules, and construct generalizations.</p></div></li>
              <li><div><h3>Neuron Networks</h3><p>Study how networks of idealized neurons could represent and form concepts.</p></div></li>
              <li><div><h3>Computational Complexity and Problem Solving</h3><p>Develop criteria for efficient computation, rather than relying on exhaustive search over possible solutions.</p></div></li>
              <li><div><h3>Self-Improvement</h3><p>Investigate methods by which machines might improve their own performance.</p></div></li>
              <li><div><h3>Abstractions</h3><p>Explore ways of extracting general concepts from sensory observations and other data.</p></div></li>
              <li><div><h3>Randomness and Creativity</h3><p>Consider whether guided randomness might contribute to creative problem solving and the generation of novel ideas.</p></div></li>
            </ol>
            <p class="dc-note">These were research objectives and conjectures, not a list of problems solved at the conference.</p>
          </section>
          <section>
            <h2>What Had Already Been Achieved?</h2>
            <p>Research in several of these areas had already begun. However, the available models and systems were still limited, and many fundamental questions remained open.</p>
            <dl class="dc-timeline">
              <div><dt>1943</dt><dd><a href="/ai/foundations/artificial-neuron/">McCulloch–Pitts Neuron</a> — a logical model of neural computation, without a learning rule.</dd></div>
              <div><dt>1950</dt><dd>Alan Turing proposed the imitation game as a way to evaluate machine intelligence.</dd></div>
              <div><dt>1954</dt><dd>The Georgetown–IBM demonstration translated selected Russian sentences into English using limited vocabulary and grammatical rules.</dd></div>
              <div><dt>1955</dt><dd>The Dartmouth proposal acknowledged partial results in neural networks and computational complexity, while emphasizing unresolved theoretical questions.</dd></div>
            </dl>
            <p>The Dartmouth project brought these early efforts together under a common research agenda. It did not introduce a general language model or solve human intelligence.</p>
          </section>
          <section>
            <h2>Original Proposal</h2>
            <p><a href="https://www-formal.stanford.edu/jmc/history/dartmouth/dartmouth.html" target="_blank" rel="noopener noreferrer">A Proposal for the Dartmouth Summer Research Project on Artificial Intelligence ↗</a></p>
            <p>McCarthy, J., Minsky, M. L., Rochester, N., &amp; Shannon, C. E. (1955). Research proposal dated August 31, 1955.</p>
            <p class="dc-note">Historical context: <a href="https://ai.stanford.edu/~nilsson/QAI/qai.pdf" target="_blank" rel="noopener noreferrer">The Quest for Artificial Intelligence — Nils J. Nilsson ↗</a></p>
          </section>
        </div>
    design:
      columns: '1'
---
