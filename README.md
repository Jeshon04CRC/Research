# Virtual Manatee — Research Papers

Literature collection for the **virtual manatee locomotion study**: a Caribbean manatee agent built in Unity whose swimming is generated with **reinforcement learning (RL)**, evaluated through an online video study that compares generated motion against footage of real manatees. This pilot precedes immersive VR testing and supports a poster submission to **IEEE VR 2027**.

The repository gathers 20 papers in two groups, each with a summary PDF written for this study.

---

## 📁 Repository structure

```
Research/
├── Paper Summaries for the Manatee Study.pdf      ← full document: all 20 summaries + synthesis
├── references.bib                                 ← BibTeX entries for all 20 papers
├── README.md
│
├── 1) Similar Papers/
│   ├── 0. Summaries - Similar Papers.pdf          ← summaries of the 10 papers in this folder
│   └── 1. … 10.  (original papers)
│
└── 2) Facial Expression Papers/
    ├── 0. Summaries - Facial Expression Papers.pdf
    └── 1. … 10.  (original papers)
```

**Naming convention:** `N. Short descriptive title.pdf`. The number is the paper's ID inside its folder. In the summaries, papers are referred to as **S1–S10** (Similar Papers) and **E1–E10** (Facial Expression Papers).

---

## 📄 What each summary contains

Every paper is summarized in five parts:

| Part | Content |
|---|---|
| **Introduction** | The problem and research question |
| **Study** | Design, sample size (N), stimuli and measures |
| **Results** | Main findings, with key numbers from the original paper |
| **Conclusion** | What the authors conclude |
| **Use for the manatee study** | How the paper informs the generated-vs-real locomotion study or the poster |

The full document (`Paper Summaries for the Manatee Study.pdf`) also includes a **synthesis table** ranking all 20 papers by relevance to the current study.

---

## 1) Similar Papers

Animal agents, appearance, social presence, empathy and the uncanny valley.

| # | Paper | Authors & venue | Key takeaway | Relevance |
|---|---|---|---|:---:|
| 1 | [Influence of Animal-Agent Appearance on Pro-environmental Behavior and Targeted Attention in Young Adults](<1) Similar Papers/1. Animal-Agent Appearance on Pro-environmental Behavior - Manatee VR.pdf>) | Law, Arce-Méndez, Cubero-Pardo and Zielasko (ITCR / CONARE / DTU). Manuscript from our own research group. | Appearance alone does not change behavior; the agent adds clarity. | ⭐⭐⭐ |
| 2 | [The Influence of Game Character Appearance on Empathy and Immersion: Virtual Non-Robotic Versus Robotic Animals](<1) Similar Papers/2. Game Character Appearance on Empathy and Immersion - Virtual vs Robotic Animals.pdf>) | Sierra Rativa, Postma and Van Zaanen (2020). Simulation & Gaming, 51(5), 685–711. | Congruent body and expression give more empathy and immersion. | ⭐⭐ |
| 3 | [Human-Animal Interaction in Immersive Virtual Reality: The Role of Social Presence and Positive Effects](<1) Similar Papers/3. Human-Animal Interaction in VR - Social Presence and Positive Effects.pdf>) | Wanali, Dresel and Jochems (2024). Mensch und Computer (MuC '24), ACM. | Animal behavior and interactivity raise social presence. | ⭐⭐ |
| 4 | [The Influence of Social Entities in Virtual Reality Games on Player Experience and Immersion](<1) Similar Papers/4. Social Entities in VR Games - Player Experience and Immersion.pdf>) | Liszio, Emmerich and Masuch (2017). FDG '17, ACM. | A non-interactive or unnatural agent can worsen the experience. | ⭐ |
| 5 | [Empathy Toward Virtual Humans Depicting a Known or Unknown Person Expressing Pain](<1) Similar Papers/5. Empathy Toward Virtual Humans Expressing Pain.pdf>) | Bouchard et al. (2013). Cyberpsychology, Behavior, and Social Networking, 16(1), 61–71. | Co-presence predicts empathy toward virtual characters. | ⭐ |
| 6 | [Is there an uncanny valley of virtual animals? A quantitative and qualitative investigation](<1) Similar Papers/6. Uncanny Valley of Virtual Animals - Virtual Cats.pdf>) | Schwind, Leicht, Jäger, Wolf and Henze (2018). International Journal of Human-Computer Studies, 111, 49–61. | Intermediate realism is eerie; go fully natural or clearly stylized. | ⭐⭐ |
| 7 | [The uncanny valley of a virtual animal](<1) Similar Papers/7. Uncanny Valley of a Virtual Animal - Virtual Pandas.pdf>) | Sierra Rativa, Postma and Van Zaanen (2022). Computer Animation and Virtual Worlds, 33, e2043. | Familiarity valley for still and moving pandas; reusable scales. | ⭐⭐⭐ |
| 8 | [Does the uncanny valley exist? An empirical test of the relationship between eeriness and the human likeness of digitally created faces](<1) Similar Papers/8. Does the Uncanny Valley Exist - Eeriness and Human Likeness.pdf>) | Burleigh, Schoenherr and Lacroix (2013). Computers in Human Behavior, 29, 759–771. | Mostly linear; the valley appears with category conflict. | ⭐⭐ |
| 9 | [Empirical evaluation of the uncanny valley hypothesis fails to confirm the predicted effect of motion](<1) Similar Papers/9. Uncanny Valley Fails to Confirm the Effect of Motion.pdf>) | Piwek, McKay and Pollick (2014). Cognition, 130, 271–277. | Better motion quality raises acceptability; motion does not deepen the valley. | ⭐⭐⭐ |
| 10 | [A review of empirical evidence on different uncanny valley hypotheses: support for perceptual mismatch as one road to the valley of eeriness](<1) Similar Papers/10. Review of Uncanny Valley Hypotheses - Perceptual Mismatch.pdf>) | Kätsyri, Förger, Mäkäräinen and Takala (2015). Frontiers in Psychology, 6, 390. | Perceptual mismatch between features is the best-supported route. | ⭐⭐⭐ |

## 2) Facial Expression Papers

How people read emotions from the faces, bodies and tails of animals, robots and virtual agents.

| # | Paper | Authors & venue | Key takeaway | Relevance |
|---|---|---|---|:---:|
| 1 | [Facial expressions contribute more than body movements to conversational outcomes in avatar-mediated virtual environments](<2) Facial Expression Papers/1. Facial Expressions vs Body Movements in Avatar Communication.pdf>) | Oh Kruzic, Kruzic, Herrera and Bailenson (2020). Scientific Reports, 10, 20626. | Face matters more in humans; in the manatee the body is the channel. | ⭐⭐ |
| 2 | [Evaluating Transferable Emotion Expressions for Zoomorphic Social Robots using VR Prototyping](<2) Facial Expression Papers/2. Transferable Emotion Expressions for Zoomorphic Robots in VR.pdf>) | Macdonald, Bretin and ElSayed (2024). arXiv:2410.15486. | VR allows testing modalities; tail and body are valid channels. | ⭐ |
| 3 | [Younger and Older Users' Recognition of Virtual Agent Facial Expressions](<2) Facial Expression Papers/3. Younger and Older Users Recognition of Virtual Agent Facial Expressions.pdf>) | Beer, Smarr, Fisk and Rogers (2015). International Journal of Human-Computer Studies, 75, 1–20. | Age changes how expressions are read; dynamic does not always help. | ⭐ |
| 4 | [Interactions With an Empathetic Agent: Regulating Emotions and Improving Engagement in Autism](<2) Facial Expression Papers/4. Empathetic Agent for Emotion Regulation in Autism.pdf>) | Javed and Park (2019). IEEE Robotics & Automation Magazine, 26(2), 40–48. | Model of adaptive behavior for future work. | ⭐ |
| 5 | [Designing Persuasive Interactions With Pet-Type Virtual Agents: Effects of Emotion and Context in Mixed Reality](<2) Facial Expression Papers/5. Persuasive Pet-Type Virtual Agents in Mixed Reality.pdf>) | Sumi and Harada (2025). AHFE 2025, vol. 199, 996–1005. | Medium changes perception; supports video pilot, then VR. | ⭐⭐ |
| 6 | [The Zoomorphic Miro Robot's Affective Expression Design and Perceived Appearance](<2) Facial Expression Papers/6. Zoomorphic MiRo Robot Affective Expression Design.pdf>) | Ghafurian, Lakatos and Dautenhahn (2022). International Journal of Social Robotics, 14, 945–962. | Online video study (N = 116); anthropomorphism as a covariate. | ⭐⭐ |
| 7 | [Enhancing emotional expression in cat-like robots: strategies for utilizing tail movements with human-like gazes](<2) Facial Expression Papers/7. Cat-Like Robot Emotional Expression with Tail and Gaze.pdf>) | Wang, Li, Wang, Yang, Peng and Fu (2024). Frontiers in Robotics and AI, 11, 1399012. | Tail amplitude and frequency change emotion, animacy and likability. | ⭐⭐⭐ |
| 8 | [Category-dependent contribution of dog facial and bodily cues in human perception of dog emotions](<2) Facial Expression Papers/8. Dog Facial and Bodily Cues in Human Perception of Emotions.pdf>) | Guo, Correia-Caeiro and Mills (2024). Applied Animal Behaviour Science, 280, 106427. | Body and motion style carry emotion; model for an online study. | ⭐⭐⭐ |
| 9 | [Humans attribute emotions to a robot that shows simple behavioural patterns borrowed from dog behaviour](<2) Facial Expression Papers/9. Humans Attribute Emotions to a Robot with Dog Behaviour.pdf>) | Gácsi, Kis, Faragó, Janiak, Muszyński and Miklósi (2016). Computers in Human Behavior, 59, 411–419. | Dog-based behavior is recognized; there is an order effect. | ⭐⭐⭐ |
| 10 | [Evaluating the accuracy of facial expressions as emotion indicators across contexts in dogs](<2) Facial Expression Papers/10. Dog Facial Expressions as Emotion Indicators Across Contexts.pdf>) | Bremhorst, Mills, Würbel and Riemer (2022). Animal Cognition, 25, 121–136. | Code behavior and validate with sensitivity and specificity. | ⭐⭐ |

⭐⭐⭐ high · ⭐⭐ medium · ⭐ low relevance to the current generated-vs-real locomotion study.

---

## 🧭 The idea that ties the literature together

1. **Appearance alone is a weak lever.** Our previous manatee study (S1) found no difference between a realistic and a cartoon agent; the agent's presence mainly improved clarity.
2. **Motion quality drives acceptance.** Natural motion raises the acceptability of characters and degraded motion lowers it (S9).
3. **Mismatch, not realism, causes rejection.** The best-supported explanation of the uncanny valley is a perceptual mismatch between features of different realism (S10), which also appears in virtual animals (S6, S7).
4. **The body and tail carry the signal.** In animals and animal-like agents, body and tail kinematics convey internal states (E7, E8, E9). The manatee's face is barely expressive, so locomotion is its main channel.

➡️ **Therefore:** comparing RL-generated locomotion against real manatee footage is the most direct way to test whether the agent's behavior is believable, before moving to immersive VR (E5, S3, S4).

### Must-read papers for the poster

| ID | Why |
|---|---|
| **S9** Piwek et al. 2014 | Central motivation: motion quality has a measurable effect on acceptance |
| **S10** Kätsyri et al. 2015 | Theoretical frame: form–motion coherence (perceptual mismatch) |
| **S1** Law et al. | Direct predecessor with the same manatee agent |
| **E8** Guo et al. 2024 | Methodological model for an online study with naturalistic animal videos |
| **E9** Gácsi et al. 2016 | Animal behavior as a design model; order effect → supports counterbalancing |
| **E7** Wang et al. 2024 | Tail amplitude and frequency as measurable motion parameters |

---

## 📚 Citing

All 20 papers are in [`references.bib`](references.bib). Keys follow the pattern `firstauthorYEARkeyword`, for example:

```latex
\cite{piwek2014motion, katsyri2015review, sierrarativa2022uncanny}
```

> **Note:** S1 (Law et al.) is an unpublished manuscript from our own group. For anonymized submissions, cite it in the third person or as anonymized work, following the IEEE VR guidelines.

---

## ℹ️ Notes

- The original papers are kept here for internal research use only; copyright belongs to their authors and publishers.
- Sample sizes and results in the summaries were taken directly from the original PDFs.
- Author: Jefferson J. Salas Cordero, Instituto Tecnológico de Costa Rica (ITCR).
