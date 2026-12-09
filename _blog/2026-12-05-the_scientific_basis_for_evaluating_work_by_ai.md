---
title: "The scientific basis for evaluating work by AI"
layout: page
math: mathjax
description: "How should AI-generated work be evaluated scientifically? A practical framework for testing validity, error rates, uncertainty, evidence, agent behaviour and real-world outcomes."
date: 2026-12-05
category: ai

tags:
  - ai
  - biotechnology

---

<p>{{ page.date | date: "%Y-%m-%d" }}</p>

AI systems can now search literature, write and execute code, analyse data, propose experiments, operate software and coordinate multi-step scientific work.
As these systems take on more consequential tasks, we need to know how often they are correct, where they fail, which failures matter, how much uncertainty remains, and what evidence is sufficient to rely on their output for a particular decision.

A growing collection of open-source libraries, model providers and commercial platforms has introduced terms such as *evals*, *judges*, *guardrails*, *traces*, *benchmarks* and *agent evaluations*.
These names are useful within individual systems, but they do not provide a common scientific methodology.
Here, terms are defined by what is being measured and how the measurement is used.
A deterministic assertion, human review, LLM judge, prospective experiment and clinical outcome are different forms of evidence and should be treated according to their statistical and scientific properties rather than the product category assigned to them.

The underlying problem is familiar from statistics, experimental science and engineering.
A measurement is useful only when the quantity of interest is defined, the measurement procedure has known error characteristics, the sampled cases support the intended inference, and the resulting evidence is connected to an explicit decision.
AI evaluation can be organised in the same way.

A useful evaluation chain is:

<div class="math-responsive" markdown="block">
$$
\text{requirement}
\rightarrow
\text{construct}
\rightarrow
\text{observable}
\rightarrow
\text{evaluator}
\rightarrow
\text{evidence}
\rightarrow
\text{decision}
$$
</div>

A requirement states what the system must achieve or avoid.
The construct is the property of interest, such as factual correctness, evidence completeness, safe tool use, experimental utility or calibrated uncertainty.
The observable is what can be measured, such as an expert label, an assay result, a tool-state change, a retrieved document or a numerical error.
The evaluator maps that observable to a score or decision, and the decision rule determines whether the system is accepted, rejected, escalated, modified or monitored.

This structure applies to a human analyst, an AI model, an autonomous agent and a human-AI team.
It also separates the system producing an answer from the process used to establish whether that answer should be trusted.

## Define the decision before the metric

An evaluation needs a context of use.
The same model may be suitable for exploratory literature review and unsuitable for a clinical or regulatory decision because the acceptable error rates, evidence requirements, and consequences differ.
NIST treats testing, evaluation, verification, and validation as lifecycle activities tied to the application context, and FDA's current draft guidance for AI used in drug and biological product regulatory decision-making similarly assesses credibility for a defined context of use [3,4].

Verification and validation answer different questions.
Verification asks whether the system implemented and executed specified requirements correctly.
Validation asks whether the system is fit for its intended use.
A deterministic check that an agent passed the correct compound identifier to an assay-planning tool is verification; a prospective study showing that its ranking improves useful hit discovery under realistic laboratory conditions is validation.

The evaluation unit should therefore be the deployed system.
For an agent this can include the foundation model, prompts, retrieval, tools, databases, application code, policies, environmental state, human approvals, and downstream scientific processes.
A benchmark score for the foundation model is useful for model selection, but it does not establish the performance of this assembled system on a specific scientific decision [1,3].

The required evidence should rise with the consequence of error, the system's influence on the decision, and the remaining uncertainty.
This is a risk principle rather than a numerical regulatory formula.
ICH Q9(R1) applies the same general logic to pharmaceutical quality risk management by linking the formality of risk assessment to uncertainty, complexity, and criticality [5].
A model used to suggest papers for an exploratory meeting can tolerate a different validation burden from a model that selects patient treatment or generates evidence used in a regulatory submission.

## Find the failures that matter

Known obligations should be specified before deployment.
Access controls, data-integrity rules, statistical requirements, laboratory safety constraints, and permanent scientific invariants do not need to be discovered through production failures.
Hazard methods such as Failure Mode and Effects Analysis or fault-tree analysis can help identify these cases when the consequences justify formal analysis [5].

Unknown failures require empirical discovery.
Husain and Shankar recommend reviewing real system traces, recording open-ended observations, grouping related observations into failure modes, and refining the taxonomy as new cases are examined [1].
Their use of open coding, axial coding, and theoretical saturation is valuable because it allows the failure taxonomy to emerge from observed behaviour instead of forcing every problem into a prewritten rubric.

The commonly suggested numbers in this workflow are engineering heuristics, not statistical guarantees.
Reviewing roughly 30 traces manually before using an agent to assist, or beginning from a pool of around 100 diverse traces, can be a practical way to learn how a system fails [1].
Those numbers do not justify a claim such as "the harmful error rate is below 0.1%".
That claim requires a sampling design and sample size derived from the probability being estimated.

Sampling also determines what an evaluation result means.
Random sampling can estimate the prevalence of failures in deployment if the sampling probabilities are known.
Targeted sampling, clustering, active learning, and adversarial search are useful for finding rare or informative failures, but the resulting sample is intentionally biased.
A targeted sample can show that a failure exists and help characterise it; it cannot be read directly as the production failure rate.

Synthetic data serve a similar purpose.
They are useful for coverage, rare scenarios, and controlled stress tests, especially before production data exist.
They are weak evidence for deployment prevalence because the generator determines which behaviours can appear.
In specialised domains such as medicine or chemistry, synthetic examples may also miss structures, edge cases, or population features that the generating model does not represent well [1].

This produces two distinct evaluation activities.
Exploratory evaluation discovers unknown failure modes and improves the measurement system.
Confirmatory evaluation tests pre-specified claims, metrics, thresholds, and decision rules on protected data.
A dataset repeatedly used for prompt tuning, evaluator tuning, and system selection becomes development data even if it was originally called a test set.

## Treat the evaluator as a measurement instrument

The cheapest valid evaluator should be used for each requirement.
Deterministic properties should usually be tested with code: schema validity, unit consistency, database state, required fields, authorised tool use, numerical tolerances, and reproducible analysis outputs.
Human review or learned evaluators are appropriate when the property requires judgement.

An LLM judge is a classifier when it assigns a pass or fail label.
Its performance should therefore be measured in the same way as any other binary classifier.
For safety-oriented evaluation, defining the positive class as **error present** is often convenient because sensitivity then means the fraction of true errors detected.
The positive class must always be stated explicitly.

For true label $$Y$$ and evaluator decision $$\hat Y$$:

<div class="math-responsive" markdown="block">
$$
\text{Sensitivity}=\frac{TP}{TP+FN},
\qquad
\text{Specificity}=\frac{TN}{TN+FP}
$$
</div>

<div class="math-responsive" markdown="block">
$$
\text{PPV}=\frac{TP}{TP+FP},
\qquad
\text{NPV}=\frac{TN}{TN+FN}
$$
</div>

Sensitivity and specificity describe performance conditional on the true class.
Positive and negative predictive values also depend on how common the error is in the evaluated population.
This distinction matters when a judge is validated on a balanced dataset but deployed on rare failures.

If error prevalence is $$\pi$$, sensitivity is $$Se$$, and specificity is $$Sp$$, then:

$$
PPV =
\frac{Se\pi}
{Se\pi+(1-Sp)(1-\pi)}
$$

A judge can therefore have high sensitivity and specificity and still generate many false alarms when the true error is rare.
For strongly imbalanced outcomes, precision-recall analysis is often more informative than ROC analysis because precision directly reflects the false-positive burden at the observed prevalence [7].

Human labels also require validation.
A single domain expert is efficient for early failure discovery because one person can maintain a coherent definition while learning the product.
For high-consequence reference data, multiple qualified reviewers should usually assess cases independently before discussion, with a defined adjudication process.
Inter-rater agreement measures reproducibility of judgement, not scientific truth; Cohen's kappa can also behave counterintuitively under strong prevalence imbalance, so raw agreement and the confusion table should remain visible [11].

The evaluator-development data should be separated from the final test data.
Prompt examples, model choices, threshold tuning, and repeated inspection of disagreement cases all leak information from the development set into the evaluator.
A final protected set gives an estimate on cases that did not influence those choices.
Shankar et al. formalised this human-in-the-loop problem in EvalGen, where evaluation criteria and LLM-assisted evaluators are iteratively refined against human preferences rather than accepted as self-validating [2].

A second model is another measurement instrument, not proof of independence.
Two models may share training data, architectures, benchmarks, prompting assumptions, or correlated blind spots.
LLM-as-judge studies have documented position, verbosity, and self-preference biases, so agreement between models should be validated empirically [6].
Independence becomes stronger when the verification channel uses different information or a different physical process, such as independent code, blinded expert review, an orthogonal assay, or prospective outcome data.

## Quantify uncertainty and asymmetric error

A point estimate without uncertainty can make weak evidence look precise.
For a binomial failure rate, confidence or credible intervals should accompany the estimate, especially when failures are rare.
If zero failures are observed in $$n$$ independent representative trials, a one-sided $$1-\alpha$$ upper bound is:

$$
p_{\max}=1-\alpha^{1/n}
$$

At 95% confidence this is approximately $$3/n$$, the rule of three [10].
Zero failures in 100 trials therefore supports an approximate upper 95% bound near 3%, not a claim of zero risk.
Under the same assumptions, demonstrating an error rate below $$10^{-3}$$ with zero observed failures requires about 3,000 independent trials.

Repeated runs of the same task are not independent evidence about generalisation.
If an agent is run 50 times on each of 20 tasks, the resulting 1,000 outputs contain within-task stochasticity and between-task variation.
A hierarchical model, mixed-effects model, generalised estimating equation, or cluster bootstrap can represent that dependence.
The unit of inference must be defined before sample size or confidence intervals are interpreted.

Probabilistic systems should also be evaluated for calibration.
A calibrated system that assigns probability 0.8 to an event should be correct about 80% of the time among comparable predictions near 0.8.
Calibration and discrimination are different properties; a system can rank cases correctly while assigning probabilities that are systematically too high or too low [9].

For binary probabilistic predictions, the Brier score is:

$$
BS=\frac{1}{n}\sum_{i=1}^{n}(\hat p_i-y_i)^2
$$

The Brier score is a proper scoring rule, so expected score is optimised by reporting the true probability under the scoring model [8].
Calibration plots, Brier score, log loss, and subgroup analysis are useful when a system produces probabilities that influence decisions.

Decision thresholds should follow the consequences of errors.
If $$p$$ is the calibrated probability of an adverse condition, $$C_{FP}$$ is the cost of an unnecessary intervention, and $$C_{FN}$$ is the cost of missing the adverse condition, then under a simple binary-loss model intervention is preferred when:

$$
p >
\frac{C_{FP}}{C_{FP}+C_{FN}}
$$

A threshold of 0.5 has no special status unless the costs are symmetric.
In drug discovery, missing a toxic compound and incorrectly rejecting a viable compound can differ greatly in consequence.
The evaluation should therefore report the error classes separately and connect the decision rule to their expected costs.

Bayesian updating provides a natural way to combine uncertain evidence.
For hypothesis $$H$$ and evidence $$E$$:

$$
P(H\mid E)=\frac{P(E\mid H)P(H)}{P(E)}
$$

A validated evaluator contributes evidence through its likelihood ratio; it does not convert a hypothesis into truth.
This is useful for scientific agents because independent evidence can accumulate across literature, computation, assays, and prospective outcomes while preserving uncertainty at each stage.

Abstention should also be treated as a system action.
A scientific agent may request another assay, retrieve more evidence, escalate to a statistician, or decline to execute an unsafe tool call when uncertainty is too high.
Selective prediction formalises the trade-off between coverage and conditional error [12].
A system should not receive an apparent accuracy benefit merely by abstaining on every difficult case, so coverage and the distribution of abstentions must be evaluated with the error rate.

## Evaluate the agent as a process and an outcome

Agentic systems need both end-to-end and trajectory evaluation.
End-to-end evaluation asks whether the required final state was achieved.
Trajectory evaluation asks how the system reached that state, whether constraints were preserved, and where failure first appeared.
A correct final answer does not prove that an unsafe, unauthorised, or irreproducible path was acceptable.

For a tool action, evaluate the transition explicitly.
Let $$S_t$$ be the state before the action, $$A_t$$ the proposed action, $$O_{t+1}$$ the tool result, and $$S_{t+1}$$ the resulting external state.
A consequential transition should allow separate checks of the precondition, authorisation, tool choice, arguments, execution, returned result, and postcondition.

For example, a compound-ordering agent can choose the correct procurement tool and still fail by using the wrong compound identifier, omitting approval, misreading a returned error, or claiming that an order succeeded before the inventory state changed.
The final state should therefore be queried independently where possible.
The agent's description of success is not evidence that the external action occurred.

Traces should preserve enough provenance to reconstruct these decisions.
At minimum, record the system and model version, prompts, retrieved evidence identifiers, tool calls and arguments, tool results, external-state changes, human interventions, evaluator versions, timestamps, and final outcome.
Scientific systems should also retain source data, analysis code, transformations, statistical model specifications, assay identifiers, and relevant version information.

A useful provenance chain is:

<div class="math-responsive" markdown="block">
$$
\text{source}
\rightarrow
\text{transformation}
\rightarrow
\text{claim}
\rightarrow
\text{action}
\rightarrow
\text{outcome}
$$
</div>

This makes individual claims inspectable.
For a literature agent, evaluation can ask whether each claim is supported by its cited source, whether material contradictory evidence was omitted, whether the evidence applies to the target population, and whether uncertainty was represented correctly.
For a statistical-analysis agent, deterministic tests can verify data inclusion, units, denominators, model specification, numerical results, and reproducibility, while expert review assesses whether the estimand and interpretation are scientifically correct.

The first upstream failure is often the most useful diagnostic point because downstream errors can be consequences of the same initial defect [1].
Safety analysis may still need to record additional independent failures because multiple safeguards can fail in the same trajectory.
A transition failure matrix can then show where failures cluster, while failure rates and expected-loss weighting distinguish common minor problems from rare severe ones.

Long-horizon reliability should be measured at the trajectory level.
If 100 required independent steps each succeeded with probability 0.99, end-to-end success would be only $$0.99^{100}\approx0.366$$.
Real agent failures are correlated, and recovery mechanisms can change this relationship, so multiplying local success rates is not a reliable model.
The calculation shows why high per-step accuracy alone does not establish long-horizon reliability.

## Confirm the result in the intended scientific setting

A mature evaluation programme needs separate data for discovery, regression, estimation, and confirmation.
Discovery data are selected to reveal unknown failures.
Regression data preserve known failures and permanent invariants.
Estimation data are sampled from the deployment population so that rates have interpretable denominators.
Confirmatory data are protected from development and, where practical, collected prospectively.

Candidate systems should be compared on paired tasks whenever possible.
Pairing controls for task difficulty because each system faces the same cases.
Human presentation order or system identity should be randomised or blinded where those factors could influence judgement.
Effect sizes and uncertainty should be reported; a leaderboard difference such as 0.842 versus 0.839 is not meaningful by itself.

Prospective validation is especially useful in science because reality can provide a reference that is independent of both human and model opinion.
Suppose an agent ranks compounds for a costly assay.
Historical data can be used for development, but the stronger test freezes the ranking procedure, selects compounds prospectively across predefined rank strata, assays them under blinded conditions, and compares observed hit rates with predicted probabilities.

The same design can measure enrichment, sensitivity among discovered hits, positive predictive value, calibration, and expected utility.
If the agent reports probabilities, proper scoring rules should be retained instead of evaluating only the top-ranked compounds.
Otherwise a model can improve apparent top-k hit rate while becoming poorly calibrated across the remaining candidates.

Scientific strategy systems require the same discipline at a longer timescale.
A project-ranking agent creates selection bias if only highly ranked projects are funded and therefore only those projects produce outcomes.
Borderline randomisation, explicit exploration, or causal methods may be needed to learn whether the ranking policy itself improves outcomes.
Observed success among selected projects is not enough to establish the causal value of the selection policy.

Production monitoring answers a different question from continuous-integration testing.
CI asks whether a change broke known behaviour.
Production monitoring asks what distribution the deployed system is encountering and whether performance is changing.
CI may deliberately oversample difficult regressions; production estimates require deployment-aware denominators.

Monitoring should include input and output shift, evaluator-positive rate, human override, abstention, tool failure, latency, cost, and delayed scientific outcomes where available.
Evaluator drift must also be monitored because the judge can change when its model, prompt, context, or deployment distribution changes.
A test that is saturated can be run less often when it has low marginal value, but permanent safety invariants, regulatory requirements, and severe historical regressions should remain as release gates.

The operational definition of trust is therefore narrow.
A system is trusted for a specified use when its requirements are explicit, important failures have been sought deliberately, its evaluators have measured operating characteristics, uncertainty and asymmetric errors are quantified, consequential claims have independent or prospective evidence where feasible, provenance permits reconstruction of failures, and deployment continues to test the assumptions under which the system was accepted.
Trust is a conclusion from accumulated evidence for a defined decision, not a property assigned once to a model.

## References

[1] Husain H, Shankar S.
AI Evals: Everything You Need to Know.
2026.
<https://hamel.dev/evals-faq/>

[2] Shankar S, Zamfirescu-Pereira JD, Hartmann B, Parameswaran A, Arawjo I.
Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.
Proceedings of UIST.
2024:1-14.
doi:10.1145/3654777.3676450.
<https://doi.org/10.1145/3654777.3676450>

[3] National Institute of Standards and Technology.
Artificial Intelligence Risk Management Framework (AI RMF 1.0).
NIST AI 100-1.
2023.
doi:10.6028/NIST.AI.100-1.
<https://doi.org/10.6028/NIST.AI.100-1>

[4] US Food and Drug Administration.
Considerations for the Use of Artificial Intelligence to Support Regulatory Decision-Making for Drug and Biological Products.
Draft Guidance.
January 2025.
[https://www.fda.gov](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/considerations-use-artificial-intelligence-support-regulatory-decision-making-drug-and-biological)

[5] International Council for Harmonisation.
ICH Q9(R1): Quality Risk Management.
2023.
<https://www.ich.org/page/quality-guidelines>

[6] Zheng L, Chiang WL, Sheng Y, et al.
Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.
Advances in Neural Information Processing Systems.
2023.
https://proceedings.neurips.cc/
<https://doi.org/10.48550/arXiv.2306.05685>


[7] Saito T, Rehmsmeier M.
The Precision-Recall Plot Is More Informative than the ROC Plot When Evaluating Binary Classifiers on Imbalanced Datasets.
PLoS ONE.
2015;10(3):e0118432.
doi:10.1371/journal.pone.0118432.
<https://doi.org/10.1371/journal.pone.0118432>

[8] Brier GW.
Verification of Forecasts Expressed in Terms of Probability.
Monthly Weather Review.
1950;78(1):1-3.
doi:10.1175/1520-0493(1950)078<0001:VOFEIT>2.0.CO;2.
<https://doi.org/10.1175/1520-0493(1950)078%3C0001:VOFEIT%3E2.0.CO;2>

[9] Guo C, Pleiss G, Sun Y, Weinberger KQ.
On Calibration of Modern Neural Networks.
Proceedings of ICML.
2017.
<https://proceedings.mlr.press/v70/guo17a.html>

[10] Hanley JA, Lippman-Hand A.
If Nothing Goes Wrong, Is Everything All Right? Interpreting Zero Numerators.
JAMA.
1983;249(13):1743-1745.
doi:10.1001/jama.1983.03330370053031.
<https://doi.org/10.1001/jama.1983.03330370053031>

[11] Cohen J.
A Coefficient of Agreement for Nominal Scales.
Educational and Psychological Measurement.
1960;20(1):37-46.
doi:10.1177/001316446002000104.
<https://doi.org/10.1177/001316446002000104>

[12] Geifman Y, El-Yaniv R.
Selective Classification for Deep Neural Networks.
Advances in Neural Information Processing Systems.
2017.
https://proceedings.neurips.cc/
<https://doi.org/10.48550/arXiv.1705.08500>
