# Research basis for worked-example tutoring

This skill implements instructional mechanisms from Cognitive Load Theory (CLT), anchored in Chen, Retnowati, Chan, & Kalyuga (2023).

## Primary source

Chen, O., Retnowati, E., Chan, B. K. Y., & Kalyuga, S. (2023).
The effect of worked examples on learning solution steps and knowledge transfer.
*Educational Psychology*, 43(8), 914–928.
https://doi.org/10.1080/01443410.2023.2273762

## Core theoretical mechanisms

### Human cognitive architecture

CLT models learning through the interaction between limited working memory and effectively unlimited long-term memory (Sweller et al., 2019; Paas & van Merriënboer, 2020):

- **Borrowing and reorganising principle**: novices acquire complex schemas most efficiently by studying and reorganizing worked solutions from others.
- **Randomness as genesis principle**: without a model, novices search by trial and error, generating and testing candidate moves until working memory saturates.
- **Narrow limits of change principle**: working memory can process only a small number of interacting new elements simultaneously (Cowan, 2001).
- **Information store and environmental organising principles**: tested schemas move into long-term memory and later return to working memory as a single chunk.

### Element interactivity and expertise reversal

- **Element interactivity** (Sweller, 2010) measures how many elements a learner must hold and relate in working memory at once.
- Worked examples outperform unguided problem solving when element interactivity is **high relative to the learner's prior knowledge**, not when material consists of isolated low-interactivity items (Chen et al., 2016, 2020).
- **Expertise reversal effect** (Kalyuga, 2007; Chen et al., 2017): as a learner builds schemas, a multi-element step collapses into one chunk.
  Continuing to study full worked examples then creates extraneous load and performs worse than direct problem solving.
  The tutor therefore calibrates prior knowledge first and accelerates fading when effort drops.

## Empirical findings from Chen et al. (2023)

Chen et al. (2023) compared step-by-step worked examples against unguided problem solving with novice learners (`N = 114`) solving 3-step algebraic problems ("opening across the brackets", such as `(3x + 1)(x - 2)`), measuring micro-level cognitive load (7-point Paas scale) and affective challenge/proudness after each individual step, followed by retention and near-transfer post-tests.

1. **Lower cognitive load on every step**: the worked-example group reported significantly lower cognitive load overall (`partial eta² = 0.20`, `p < .001`) and on every individual step (Step 1 `d = 0.79`, Step 2 `d = 1.00`, Step 3 `d = 0.71`).
2. **Peak relief on mid-steps during learning**: even though element interactivity decreased from Step 1 to Step 3, the worked-example benefit on cognitive load and challenge increased from Step 1 to Step 2 before dropping on Step 3.
   Mid-steps must connect both to the preceding step and to the following step, demanding working-memory resources for inter-step relations.
   This skill therefore highlights explicit mid-step bridges in every worked example.
3. **Less challenge without losing pride**: the problem-solving group experienced significantly higher perceived challenge on every step (Step 1 `d = 0.51`, Step 2 `d = 0.83`, Step 3 `d = 0.65`) but did **not** report higher proudness (`p = .35`).
   Higher step-level cognitive load correlated positively with perceived challenge (`r = 0.35` to `0.41`), and both load (`r = -0.39` to `-0.50`) and challenge (`r = -0.21` to `-0.30`) correlated negatively with retention and near-transfer scores.
4. **Superior retention and near-transfer**: the worked-example group outperformed the problem-solving group on both retention (`62.3%` vs `40.3%`, `d = 0.67`) and structurally different near-transfer problems such as `(-2x + y)²` (`45.9%` vs `36.6%`, `d = 0.37`).
   The smaller near-transfer effect reflected a short learning phase with limited time for schema automation (Sweller & Cooper, 1985), motivating dedicated retention practice before testing transfer.
5. **Relative (carry-over) step grading**: the study scored each post-test step relative to the immediately preceding step so an earlier arithmetic slip did not obscure mastery of later steps.

## Supporting CLT instructional techniques integrated

- **Backward-faded worked examples** (Renkl & Atkinson, 2003; Chen et al., 2023, p. 925): because final steps carry the lowest element interactivity and smallest worked-example effect, replace the last step first with a completion prompt, then fade earlier steps progressively.
- **Worked example–problem solving (WE–PS) pairs** (Van Gog et al., 2011; Chen et al., 2020): following a worked example immediately with an isomorphic problem motivates application and strengthens schema transfer.
- **Targeted self-explanation prompts** (Renkl, 2002): brief questions asking why a step works direct remaining working-memory capacity toward germane schema construction.

## Scope and boundaries

Chen et al. (2023) tested secondary-school mathematics tasks, while prior CLT literature demonstrates worked-example gains in both well-structured domains (mathematics, physics, geometry) and ill-structured domains (design recognition, essay writing; Rourke & Sweller, 2009; Kyun et al., 2013, 2015).
When tasks have low element interactivity or learners already possess automated schemas, direct retrieval and independent problem solving replace worked examples.
