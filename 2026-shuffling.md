---
marp: true
theme: gaia
paginate: true
---
# Translating Bags of Words: 
# How Robust are Machine Translation Models to Perturbations?

#### Presentation by Alvin Grissom II
#### DeepNLP Meeting 2026-12-3
---
# Former Undergraduate Contributors


![h:400](./2026-shuffling/SeunEisape.jpg) ![h:400](./2026-shuffling/simonbabb.jpg)
Seun Eisape and  Simon Babb


---
# Outline
- Question and Motivation
- Related Work
- Experiments and Analysis
- Ideas for Future Directions

---
# Questions
- How well can MT models optimize MT metrics when inputs are corrupted?
- Does training on corrupted inputs lead to greater resilience?
- Are some languages more robust to perturbations than others?
- How much of the the score does reordering difficulty account for?

---
# Motivation
- It's possible that MT models game metrics by outputting probable sequences with incorrect semantics.
- Low-resource languages and specialized domains (e.g., texts, social media) may have messy inputs.
- Data augmentation with corrupted inputs might help in low-resource settings.
- Non-native speakers sometimes make mistakes in, e.g., pluralization.
- TTS and especially simultaneous translation inputs are often out-of-order, have disfluencies, and have repititions.

---
# Related work
- Belinkov and Bisk (2018) use character-level perturbations to argue that NM (LSTM, CNN) models are brittle but training on same-kind corrupted inputs increases robustness.
- Niu et al. (2020) use subwords regularization to increase robustness to perturbations.
- Raunak et al. (2021) aruge that memorized training examples are more likely to hallucinate.
- Other work examines adversarial examples (Jia and Lang, 2017; Ebrahimi et al. 2018)
- Shi et al. (2022) cause serious errors by removing one character

---
##### Belinkov and Bisk (2018)
![bg 100% ](./2026-shuffling/belinkov_remove_chars.jpg)

---
##### Shi, Grissom, and Trinh (2022)
![bg right 100%](./2026-shuffling/shi_etal_remove.jpg)
- Linear decline in BLEU as characters removed on both large and small models.

---
##### Shi, Grissom, and Trinh (2022)
Deleting one character can cause severe errors.

![w:1200 sepia:0.1](./2026-shuffling/she_etal_top.jpg)

---
#### Shi, Grissom, and Trinh (2022)
Deleting one character can cause severe errors.

![w:1200 sepia:0.1](./2026-shuffling/shi_etall_bottom.jpg)

---
# But what about word-level and word order perterbations?

---
## Experiments
- Use the UN Parallel Corpus for parallel sentences in multiple languages.
    - Since some languages rely more on word order than others, this is important for generalization.

---
#### Experiment 1: Examine Word Order Sensitivity
- Progressively randomize input tokens.
- Two sets of models
    - one trained on sentences with words in random order (shuffled)
    - one trained on original sentences with no shuffling
- At test time, test with both shuffled and unshuffled sentences.

---
#### Experiment 1: Examine Word Order Sensitivity
![w:1200 sepia:1.0](./2026-shuffling/shuf_vs_unshuf.jpg)

---
###### Experiment 1: Examine Word Order Sensitivity
![w:1000](./2026-shuffling/incremental_decrease_bleu.jpg)

---
##### Experiment 2: Examine Pure Reordering Ability
- Idea: Isolate translation difficulty from reordering difficulty
- Train monolingual translation models
    - Source: shuffled text
    - Target: unshuffled text in the same language
- Model learns BOW -> unshuffled

---
##### Experiment 2: Examine Pure Reordering Ability

![w:1200 sepia:1.0](./2026-shuffling/reordering_notrans.jpg)

---
##### Experiment 3: Targeted Perturbations on English-source models
- **Lemmatize**
- **Remove articles (the, a)**
- **Remove punctuation**
- Remove demonstratives (this, that, these, etc.)
- Remove all determiners
- Remove numbers
- Remove named entities 
- Remove prepositions
- Corrupt the text by swapping two characters
- Control: random word removal

---
##### Experiment 3: Targeted Perturbations on English-source models
![w:1200 sepia:1](./2026-shuffling/lemmatization_results.jpg)

---
##### Experiment 3: Targeted Perturbations on English-source models
![w:1200 sepia:1](./2026-shuffling/articles_results.jpg)

---
##### Experiment 3: Targeted Perturbations on English-source models
![w:1200 sepia:1](./2026-shuffling/punct_results.jpg)

---
##### Experiment 3: Targeted Perturbations on English-source models
![w:1200 sepia:1](./2026-shuffling/NER-results.jpg)

---
##### Experiment 3: Targeted Perturbations on English-source models
![w:1200 sepia:0.2](./2026-shuffling/summary_perturbation.jpg)

---
##### Observations
Fluent translations with nuerous accuracy errors
![w:1230 sepia:1](./2026-shuffling/example_sentence.jpg)

---
#### Observations
- Punctuation removal has a large impact despite lacking semantic information, perhaps due to syntactic cues.
- Articles are 10% of the corpus but have little effect
- Lemmatization scores show that models rely more on tense information when word order is unavailable.
- NMT can be done to some extent when order information is unavailable, with models falling back on other signals.
- Some language pairs are inherently easier (in this domain) than others to translate when inputs are noisy.
---
#### Potential Further Directions
- Expand to LLMs
- Examine languages with freer order and case markers to determine how flexible they are.
- I'm curious about deleting case markers and the effect it would have,since they are often omitted in informal Japanese.
- Might be applicable to privacy.
- Recent work by [Desai et al. (2026)](https://arxiv.org/abs/2611.26216) argues that frontier models can identify an author with a single document.
    - How much can we corrupt a text while maintaining its essential meaning and protecting the identity of the author?