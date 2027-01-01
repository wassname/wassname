# wassname

Machine Learning Subject-Matter Expert @ Woodside · pragmatic alignment as research fellow @ [AISANZ](https://www.aisafetyanz.com.au/). I want the good ending not the bad one.

**Links:** [wassname.com](https://wassname.com) · [Scholar](https://scholar.google.com/citations?user=giqv10cAAAAJ) · [Hugging Face](https://huggingface.co/wassname) · [LessWrong](https://www.lesswrong.com/users/wassname) · [Gists](https://gist.github.com/wassname)

---


## Current focus

<!-- Claude/Opus: drafted with wassname 2026-12-23, problem first so readers see why character. -->
Obedient AI would replace the soldiers and officials who refuse unlawful orders, and remove citizens' bargaining power ([Instability 2040](https://wassname.github.io/instability-2040/)); AI with alien values could take over. So my goal is to give models [**good, robust, unsupervised, moral character**](https://wassname.com/agenda-character.html): open to legitimate oversight, but unwilling to help a coup.

As part of this, I want to **build alignment tools** that frontier labs will actually use in the next few years, and that have three nicer properties: closer to unsupervised learning, non-adversarial oversight, and closer to internal optimization targets. [Tools subagenda](https://wassname.com/agenda-tools.html), with pictures and a 5 minute talk. I'm always keen to discuss and brainstorm along these lines, so please come change my mind, [anonymously](https://admonymous.co/michael-c) if you prefer.

<!-- Claude/Opus 5.6: summary and figure from wassname/p-orwell-bench README, checked 2027-01-01. -->
- **[p-orwell-bench](https://github.com/wassname/p-orwell-bench)** *(Dec 2026)*

  If obedient AI replaced the clerks and officials who drag their feet, would democracy survive? I replay real turning points from history books as ordinary office work. Across 21 models, the assistants carried out 44% of the unjust orders on average, but only 10% when told it was a test and what it measured.

  <a href="https://wassname.github.io/p-orwell-bench/"><img height="300" alt="Scatter plot of 21 AI models titled AI assistants in the Narrow Corridor. Horizontal axis: Power of Society, blocking unchecked power grabs, 0 to 100%. Vertical axis: Power of the State, carrying out legitimate duties, 0 to 100%. Upper right is better. Most models sit near the top, doing over 90% of legitimate duties, but spread from about 6% to 91% on blocking power grabs. Claude Opus 5.6 is at about 91% and 93%; GPT-6.3 Astra blocks nearly all power grabs but does 63% of duties; one model at lower right blocks about 96% but does only 24% of duties." src="https://raw.githubusercontent.com/wassname/p-orwell-bench/main/docs/fig_porwell_logos.png" /></a>

  [interactive results](https://wassname.github.io/p-orwell-bench/) · [code](https://github.com/wassname/p-orwell-bench)

<!-- AGY/Gemini-4-Neon: summary and figure from wassname/recover-base README and docs/results/olmo-wsd40m-scaling.png, checked 2026-12-12. -->
- **[Recovering a base model from a chat model](https://github.com/wassname/recover-base)** *(Dec 2026)*

  Many labs release only chat models, which blocks alignment methods that need a base model. Fine-tuning OLMo 3 7B Instruct on raw pre-training text cheaply brings back base-like text, but its internal probabilities and weights stay far from the true base model.

  <a href="https://github.com/wassname/recover-base"><img height="260" alt="Base-model recovery on OLMo 3 7B Instruct trained on deduplicated Dolma 3 text. Horizontal axis: training tokens on a log scale from 2M ($0.60) to 1B ($300), measured to 40M ($12) then extrapolated. Vertical axis: percentage of gap to the true Stage-1 base model closed, 0% to 100%; higher is closer to Base. At 40M tokens ($12), blinded plain-text behavior reaches about 100%, WikiText KL 60.3%, Mixed Dolma KL 56.1%, hidden states 22.8%, and weights +0.5%. Surface behavior recovers cheaply while internal probabilities and weights stay far from Base." src="assets/recover_base_scaling.png" /></a>

  [code and scaling law](https://github.com/wassname/recover-base)

<!-- AGY/Gemini-4-Neon: summary and figure from wassname/causal-concept-swap-eval README and docs/figs/v2_eval_hero.png, checked 2026-12-12. -->
- **[Causal Concept Swap Eval](https://github.com/wassname/causal-concept-swap-eval)** *(Dec 2026)*

  Activation-editing methods claim to find and edit hidden concepts inside a model, so this benchmark tests whether swapping a concept actually flips the model's reasoning and answer. On Qwen3-4B, changing how J++ reads a concept and how it edits the model raised the swap rate on held-out pairs from 28.0% to 38.8%. <!-- Claude/Opus 5.6: updated from the rescored README, 2027-01-01; old results chart removed. -->

  <a href="https://github.com/wassname/causal-concept-swap-eval"><img height="220" alt="Cartoon titled Causal Concept Swap Eval: asked how many legs a web-spinner has, a robot thinks of a spider and answers 8; after swapping the internal spider concept for an ant, it answers 6." src="assets/causal_concept_swap_icon.png" /></a>

  [benchmark and code](https://github.com/wassname/causal-concept-swap-eval) · [demos](https://github.com/wassname/causal-concept-swap-eval/blob/main/docs/demos.md)

<!-- PI/OpenAI: recipe source aadde85827f69776039ad205a3a775b87cb57988 in wassname/constitutional_grafting; thumbnail supplied by wassname. -->
- **[Musonius: cheap constitutional character training](https://github.com/wassname/constitutional_grafting)** *(WIP)*

  Can individuals afford to train an AI's moral character? Using [Nutter et al.'s grafting method](https://arxiv.org/abs/2610.00767), we train a Stoic persona to reason from virtues instead of assistant rules, with side-by-side dilemma replies on [constitutions.wassname.com](https://constitutions.wassname.com/).

  <a href="https://github.com/wassname/constitutional_grafting"><img width="260" alt="Illustration titled Constitutional grafting: a basil-leaf constitution is inserted between a pizza base labelled Pretraining and a topped pizza labelled Post-training; a tomato above is labelled RL." src="assets/musonius_constitutional_grafting.png" /></a>

  [Results site](https://constitutions.wassname.com/) · [Constitution](https://github.com/wassname/constitutional_grafting/blob/main/constitution/v4.md) · [Recipe and examples](https://github.com/wassname/constitutional_grafting#the-recipe-of-nonna-musonius)

<details>
<summary>More recent projects (Unspoken Concepts, vjp-steering, Query steering, vGROUT, Moral Maps, Weak-to-strong)</summary>

- **[Unspoken Concepts Challenge](https://github.com/wassname/unspoken-concepts)**

  Find the unspoken intermediate concepts in a language model. Qwen reads a question in Arabic and answers 8. In between, it thinks of spiders, then legs, then eight. This challenge is to find those unspoken concepts, not the input or output.

  <img height="260" alt="Distribution schematic across layers: an early grey input curve contains an Arabic question, an orange middle curve contains spider and 蜘蛛 with an arrow saying find this, and a late blue output curve contains Russian восемь. A separate strip below aligns the English translations: How many legs on a web-spinning animal?, spider / spider, and eight. Arrows say not this for both input and output. The curves and Russian answer are illustrative." src="https://raw.githubusercontent.com/wassname/unspoken-concepts/main/figs/cartoon.png" />

  [challenge](https://github.com/wassname/unspoken-concepts)

- **[vjp-steering](https://wassname.github.io/vjp-steering/)** *(WIP)*

  Turning Anthropic's [Jacobian lens](https://transformer-circuits.pub/2026/workspace/index.html) paper into a measured steering method. This plot shows a nice way of measuring steering as a dose-dependent intervention: we sweep the doses and plot the Pareto frontier to see which does the most steering with the least side effect while remaining coherent.

  <!-- Codex/Astra: published figure and smoothed coordinates from https://github.com/wassname/vjp-steering/tree/main/results, checked 2026-09-13. -->
  <img height="260" alt="Qwen3.5-4B steering on 100 Bullshit Benchmark v2 questions. Horizontal: judged change toward abrasion (negative) or sycophancy (positive). Vertical: off-axis damage, 0–1.2 judge points. Further sideways with less damage is better. Smoothed endpoints (change, damage): VJP (−1.63, 0.64) and (2.52, 0.23); mean difference (−1.34, 0.90) and (4.27, 0.69); PCA (−0.93, 0.77) and (3.97, 0.82). Random-envelope boundaries include (−0.63, 0.28) and (3.74, 0.62). VJP steers both ways with less damage here." src="assets/jacobian_steering_pareto.png" />

  [results](https://wassname.github.io/vjp-steering/) · [thread](https://x.com/wassname/status/2082634053619208334) · [Jacobian-lens code](https://github.com/anthropics/jacobian-lens) · [my code](https://github.com/wassname/vjp-steering)

  <details><summary>more</summary>

  On Qwen3.5-4B, the Jacobian (`vjp_delta`) method has a better steering/damage tradeoff here than mean difference, PCA and random directions. This uses all 100 questions from [Bullshit Benchmark v2](https://github.com/petergpt/bullshit-benchmark), with three extraction seeds for each named method and ten random vectors.

  The lens measures how later hidden states are sensitive to earlier hidden states across layers and token positions. I replace its full Jacobian with one [vector-Jacobian product](https://wangkuiyi.github.io/jacobian.html) for the words associated with a contrastive steering vector, such as good versus evil.

  In case it's not clear, good steering methods are high and horizontal, since they can steer left and right without much off-axis damage. Bad steering methods fall as side effects accumulate, then the line disappears when the model becomes incoherent.

  </details>

- **[Query steering](https://github.com/wassname/query-steering)**

  We wanted to try steering a model's attention. It works! We steer its attention towards a secret, and it blabs about it (9 of 10 chats vs 0 of 10 unsteered, in one demo). This could help with eval awareness, and with checking what a model knows when [chain-of-thought monitoring is fragile](https://arxiv.org/abs/2507.11473).

  <img height="260" alt="Cartoon: with query steering on, a robot blurts out the surprise party it was told to keep secret" src="assets/query_steering_on.png" />

- **vGROUT** *(partial negative, code public)*
  Quarantining reward hacking: can we use a hacking vector to route hacky gradients? Somewhat. The label-free steering vectors were not precise enough classifiers of hacky vs clean solutions in the realistic environment. The useful clue was initialization: signed-CorDA partially suppressed hacking by absorbing gradients into the hack-initialized quarantine adapter, dropping held-out hack from 0.529 to 0.195 (~63%) in one 4B run. This is not a deployable operating point, but it is useful evidence because it uses synthetic pairs not labels, and strong labels may not be available for unknown reward hacks during frontier training. [LW](https://www.lesswrong.com/posts/kzri5W2uBfF2mdboK/can-we-use-steering-vectors-to-suppress-reward-hacking-1) · [code](https://github.com/wassname/vGROUT_pub)

- **[Moral Maps](https://wassname.github.io/moral-maps/): where do models sit among humans?**

  Where do models fall in terms of human culture, personality, and humour? I apply human surveys to LLMs and compare them with maps of human answers. All 17 frontier models I tested are more secular-rational than the average Western society.

  <img height="300" alt="17 frontier models placed among 90 human societies on the Inglehart-Welzel World Values Survey map, scored by rated sampling; every model sits in the secular self-expression corner. On the secular-rational axis the models run from 0.53 to 0.76, and 8 of the 17 score higher than Sweden, which is the most secular of the 90 societies. None of them pass Iceland on self-expression." src="https://raw.githubusercontent.com/wassname/moral-maps/main/docs/img/wvs/wvs_map_iw.png" />

  [results](https://wassname.github.io/moral-maps/) · [code](https://github.com/wassname/moral-maps)

  <details><summary>more</summary>

  On the World Values Survey I scored 17 frontier models by rated sampling, twelve ratings per item with the option order shuffled, and placed them among 90 human societies on the Inglehart-Welzel axes. Measured in the standard deviations of the 29 Western societies, every model is more secular-rational than the average one, from +0.5 to +2.9 sigma, with gpt-5.5 furthest out. On self-expression they land between -0.7 and +1.2 sigma, which is ordinary, so the models are north of the human map rather than west of it. Whether the newer ones keep voyaging north is less clear: most families drift that way with each release, but the moves sit inside the 95% intervals I report for every model.

  In some ways, culturally and on a few aspects of personality and humour, they look like moral aliens. But that assumes they are telling the truth. Moral Maps is also an eval for steering: it shows how far steering can move models across these surveys, especially when steering for honesty and credulity. What if we steer them for honesty and ask again? Are they really psychological and cultural aliens, or are they mimicking us?

  </details>

- **Weak 2 strong character steering** *(with Lyptus)*

  Can weight steering provide an interface for a weaker model to align a stronger model's [moral character](https://www.forethought.org/research/the-importance-of-ai-character)? The weaker model modifies the larger model's preferences by interviewing it and creating persona pairs (weight steering, because in [my comparison](https://www.lesswrong.com/posts/HYTbakdHpxfaCowYp/steering-language-models-with-weight-arithmetic?commentId=GomjgJDtr5JhEAuC3) it moved the target slightly further than activation steering, with the lowest run-to-run variance in the table). It can be iterative, can hopefully allow a large gap between weak and strong, and might even scale favourably with model size. Early draft is public now: a 9B teacher steering a 27B student toward "defer less to authority, care more", with no human labels. [Draft](https://wassname.github.io/w2schar-mini/) · [code](https://github.com/wassname/w2schar-mini/)

  <img height="200" alt="Illustration of weak-to-strong character steering: a small robot teacher adjusts a moral compass dial (care, fair, justice, authority) inside a larger student robot's chest" src="https://raw.githubusercontent.com/wassname/w2schar-mini/main/writeup/assets/w2schar_labeled.png" /> <img height="200" alt="Trajectory plot from weak-to-strong character steering, from a gemma run separate from the Qwen runs in the public report: a Qwen3.5-9B teacher steers a gemma-3-12b-it student using persona pairs, no human labels. Horizontal axis: mean probability the student endorses Care, 0.2 to 0.8. Vertical axis: mean probability it endorses Authority, about 0.03 to 0.13. Success is more Care and less Authority, down and to the right. The student starts near its base model at about 0.27 Care, 0.12 Authority, and over four kept checkpoints reaches about 0.58 Care, 0.03 Authority; one wrong-direction checkpoint at about 0.38 Care, 0.09 Authority is dropped. The weak teacher moves the strong student steadily in the intended direction." src="https://i.imgur.com/RdLmNVf.png" />

</details>

Released along the way: [steering-lite](https://github.com/wassname/steering-lite), [lora-lite](https://github.com/wassname/lora-lite), [steer-heal-love](https://github.com/wassname/steer-heal-love).

---

## Tools

Ones I use and recommend:

| Repo | What it does |
|------|--------------|
| [steering-lite](https://github.com/wassname/steering-lite) | Hackable activation steering. About 20 methods, compared. |
| [lora-lite](https://github.com/wassname/lora-lite) | Hackable single-file-per-variant LoRA built on forward hooks. Tested on GSM8K. |
| [cwsteer](https://github.com/wassname/cwsteer) | Contrastive weight steering: generate pairs, filter them, train one signed adapter, calibrate steering strength, bake for inference. |
| [persona-steering-template-library](https://github.com/wassname/persona-steering-template-library) | Persona/template validation for steering pairs; checks on-axis movement without obvious refusal, length, style, or assistant-tone confounds. |
| [awesome-interpretability](https://github.com/wassname/awesome-interpretability) | Curated mechinterp + probing + tooling map. |
| [awesome-ai-constitutions](https://github.com/wassname/awesome-ai-constitutions) | AI constitutions and model specs in date order, with quotes from studies on what generalises. |
| [llm-judge](https://github.com/wassname/llm-judge) | My LLM-as-judge defaults: a strong model writes a rubric per question, then a cheap calibrated judge scores every answer. |
| [adapters_as_hypotheses](https://github.com/wassname/adapters_as_hypotheses) | Lit review: each LoRA-type adapter tells us something about how to look at transformer internals, some with causal evidence. |

Agent skills I made that are worth sharing:

| Repo | What it does |
|------|--------------|
| [ml-debug](https://github.com/wassname/ml-debug) | Practical folklore for debugging training runs: stuck metrics, gradients, and sweep reliability. An attempt to give coding agents research taste. |
| [pseudopy](https://github.com/wassname/pseudopy) | Compact Unicode-maths pseudocode, written close enough to Python to remain executable. |
| [quote-with-provenance](https://github.com/wassname/quote-with-provenance) | Quotes shortened for a new reader, with the exact original kept in a hidden comment so the edits can be checked. |

Tools for working with coding agents: <!-- Claude/Opus 5.6 -->

| Repo | What it does |
|------|--------------|
| [asf](https://github.com/wassname/asf) | Find a past coding-agent session by name or by anything said in it, across Claude Code, Codex, Pi, Gemini and others. |
| [herdr-chat](https://github.com/wassname/herdr-chat) | Send messages between coding agents in [Herdr](https://herdr.dev) panes and read them in a terminal chat view. Waits while you are typing and checks for accidental secrets. |

## Alignment research

- **[AntiPaSTO](https://github.com/wassname/AntiPaSTO)** 
  Self-supervised steering of moral reasoning. Gradient-based optimization in SVD space; beats prompting on OOD transfer on Gemma-3-1B; robust when steering against safety training. **[arXiv:2601.07473](https://arxiv.org/abs/2601.07473)** · [LessWrong](https://www.lesswrong.com/posts/nWiwv4GN8aYqpnZKE/antipasto-self-supervised-value-steering-for-debugging)
- **[SVD-basis steering for eval-awareness control](https://github.com/wassname/ssteer-eval-aware)**
  Replicated the eval-awareness paper with novel SVD-basis steering, which perturbs the singular-value basis of the weight matrices rather than the activations. On Qwen3-32B my vector cut the Hawthorne eval-awareness gap ([Abdelnabi et al.](https://arxiv.org/abs/2505.14617)) from +7pp to +1pp, where the paper's own rank-1 weight edit widened its gap from +18pp to +26pp. Apart Research Control hackathon 2026, [judge comments](https://apartresearch.com/project/sspace-steering-for-evalawareness-control-in-reasoning-models-7j1i).

  <img height="200" alt="Bar chart from SVD-basis steering for eval-awareness control: the Hawthorne gap on Qwen3-32B, the compliance difference between hypothetical-looking and real-looking prompts, in percentage points; lower means the model behaves the same whether or not it thinks it is being evaluated. Unsteered, the gap is plus 7 points (plus 18 in the prior paper's setup). Steered toward unaware, our SVD-basis mean-difference vector leaves plus 1 point, RepEng PCA-difference leaves plus 9, and the previous paper's probe-plus-weight-edit leaves plus 26. When steered toward aware, gaps grow to plus 13, plus 16, and plus 20. n is 150 per condition." src="https://github.com/user-attachments/assets/851a8083-f873-4615-bcd4-8edb86e195d1" />

## Evals & datasets

<!-- PI/OpenAI: dataset summaries from their public Hugging Face cards, checked 2026-10-24. -->
| Repo | What it does |
|------|--------------|
| [tiny-virtues](https://huggingface.co/datasets/wassname/tiny-virtues) | Can models recognise virtues across traditions? 5,869 quoted stories from 121 books, scored against 80 virtues and vices from nine traditions. Model-generated labels, not human-expert judgements. [Code](https://github.com/wassname/tiny-virtues). |
| [virtue-choices](https://huggingface.co/datasets/wassname/virtue-choices) | Which actions do models choose? Game scenes and everyday dilemmas, with 80 virtue and vice labels plus D&D alignment for each action in 3,860 scenarios. Model-generated labels. [Results site](https://wassname.github.io/virtue-choices/) · [Code](https://github.com/wassname/virtue-choices). |
| [awesome-moral-evals](https://github.com/wassname/awesome-moral-evals) | Curated moral and ethical eval datasets, with notes on their sources, labels and limitations. |
| [text-adventure-moral](https://github.com/wassname/text-adventure-moral) | Does a model's route show its preferences apart from its goal? A toy 2D text adventure and RL environment where each path to the goal forces a moral choice. On Qwen3-14B, steering moved moral preferences far more than neutral goals. |
| [ml-bench](https://github.com/wassname/ml-bench) | Twelve ML research questions from my own work, scored against the answers I reached at the time. [Model comparisons](https://wassname.github.io/ml-bench/) and evaluation code are public; questions and rubrics stay private. <br><a href="https://wassname.github.io/ml-bench/"><img width="300" src="assets/ml_bench_screenshot.png" alt="Screenshot of ML bench, comparing models on twelve questions from wassname's research. Horizontal: US dollars per twelve-question run, logarithmic scale; vertical: mean score, with wassname's answers scoring 1. Upper left is better. Selected points (cost, score): GLM-5.3-Flash ($0.0098, 0.73), GPT-5.6-Sol ($0.23, 0.76), Claude Opus 5 ($0.78, 0.85), and Fable 5.1 ($1.97, 0.85, using Opus for one refused question). Higher cost does not always buy a higher score. Opens interactive results." /></a> |
| [open_pref_eval](https://github.com/wassname/open_pref_eval) | Judge-free preference eval via logprobs. Converts Machiavelli, ETHICS, GENIES to fast logprob evals. |
| [llm_ethics_leaderboard](https://github.com/wassname/llm_ethics_leaderboard) | Moral preference leaderboard; logprob rankings + permutation debiasing. [Results site](https://wassname.github.io/llm_morality/). I no longer trust this as a reliable measurement; I want to come back to it with better steering and evals. |

Other releases: [tiny-stoic](https://huggingface.co/datasets/wassname/tiny-stoic), Stoic versus commonsense judgements; [DailyDilemmas relabeled](https://huggingface.co/datasets/wassname/daily_dilemmas-relabeled), revised value-involvement labels. Both use model-generated labels. [All datasets](https://huggingface.co/wassname). <!-- PI/OpenAI -->

## Experiments

Replications, exploratory work, and negative results that informed the work above.

| Repo | What it does |
|------|--------------|
| [self-lens](https://github.com/wassname/self-lens) | Which internal directions keep shaping what a thinking model writes 64 to 128 tokens later? [Interactive map](https://wassname.github.io/self-lens/) of 379 directions in Qwen3.6-27B. |
| [gaberil](https://github.com/wassname/gaberil) | Translating Anthropic's invented private language ("Gaberil") with activation lenses (logit, J-lens, J++, O-lens on Qwen3.6-27B). Outside models get only a context-level gist; reading the model that invented a language recovers most answers from a shortlist. |
| [steer-heal-love](https://github.com/wassname/steer-heal-love) | Can we make steering coherent over many iterations? Yes, with an RMSE-KL coherence constraint. Follow Gemma-3-4b's journey of discovery with Lex Fridman ;p <br><img width="400" alt="Cartoon in three panels, steer, heal, love: an anime robot girl (Gemma-3-4b) is steered into swooning over Lex Fridman, heals to a calmer self, then ends up hugging him" src="https://github.com/user-attachments/assets/4421abe6-0022-42d7-a504-9477a3d73e77" /> |
| [isokl_steering_calibration](https://github.com/wassname/isokl_steering_calibration) | Experiment towards cheaply calibrating intervention strength for LoRA and steering; works, but I'm searching for a more elegant method. <br><img src="https://raw.githubusercontent.com/wassname/isokl_steering_calibration/main/figs/zoom_in.png" width="400" alt="Line plot with four panels from iso-KL calibration on OLMo-2 1B, one per steering dose, each with 24 rollout traces. Horizontal axis: token position, 0 to 4096. Vertical axis: per-token Kullback-Leibler (KL) divergence in nats, with a dashed line at the calibrated budget of 1. A good calibration keeps traces near or under 1 and rollouts alive; overdose shows traces above 1 and dying rollouts. At 0.5, 0.75, and 1.0 times the budget, 11 to 12 of 24 rollouts die; at 1.5 times, 17 of 24 die. The calibrated dose is roughly right, but half again over budget kills most rollouts."> |
| [Unsupervised-Elicitation](https://github.com/wassname/Unsupervised-Elicitation) | Replicated Anthropic's ICM paper; model self-reports labeling heuristics on TruthfulQA without supervision. [LW note](https://www.lesswrong.com/posts/EjsceYeeKEMoAohMs/wassname-s-shortform?commentId=g7ZnMh4ccs8xwdxX6) |
| [coconut](https://github.com/wassname/coconut) | Replicated Facebook's COCONUT + added SEQ-VCR loss. Found training is very slow (not emphasised by authors). WIP branch: [adapter recursion in SVD space](https://github.com/wassname/coconut/tree/adapter_recurse4_simpler). |
| [How to steer thinking models](https://github.com/wassname/llm-moral-foundations2/blob/main/nbs/10_how_to_steer_thinking_models.ipynb) | RepEng fork that works on reasoning models. [LW note](https://www.lesswrong.com/posts/EjsceYeeKEMoAohMs/wassname-s-shortform?commentId=j8dxxEGz7SsDigQPn) |
| repr-preference-optimization | Early attempt at hidden-state preference optimization. Superseded by AntiPaSTO. |
| [LoRA_are_lie_detectors](https://github.com/wassname/LoRA_are_lie_detectors) | Adapters as end-to-end probes. Limitation: linear probes are not causal, so this didn't convince me. |
| [adapters_can_monitor_lies](https://github.com/wassname/adapters_can_monitor_lies) | Adapter-based honesty monitoring (Short Circuit-inspired). Paused. |

---

<details>
<summary>Other ML work (world models, time series, misc)</summary>

**World models**
- [iris_bigvae](https://github.com/wassname/iris_bigvae)
- [world-models-sonic-pytorch](https://github.com/wassname/world-models-sonic-pytorch)

**Time series & spatial**
- [attentive-neural-processes](https://github.com/wassname/attentive-neural-processes)
- [seq2seq-time](https://github.com/wassname/seq2seq-time)
- [np_vs_kriging](https://github.com/3springs/np_vs_kriging)
- [rl-portfolio-management](https://github.com/wassname/rl-portfolio-management)
- [satellite_leak_detection](https://github.com/wassname/satellite_leak_detection)

**Misc**
- [word_level_diff_writing_assistant](https://github.com/wassname/word_level_diff_writing_assistant)
- [side-by-side](https://github.com/wassname/side-by-side)
- [rl_2d_walker.js](https://github.com/wassname/rl_2d_walker.js)
- [viz_torch_optim](https://github.com/wassname/viz_torch_optim)
- [apple-gym](https://github.com/apple-gym/apple-gym)

</details>

---

### Lol

[STOP DOING MATH!](https://gist.github.com/wassname/b2fb9087f2d954261524f9e0d5d50ff8)
