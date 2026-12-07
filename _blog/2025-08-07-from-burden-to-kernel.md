---
title: From burden to kernels and the geometry of rare-variant association
layout: page
math: mathjax
date: 2025-08-07
---

<p>{{ page.date | date: "%Y-%m-%d" }}</p>

For rare-variant association, much of the statistical problem can be seen in the difference between two expressions. Suppose a gene or pathway contains $$p$$ variants. The index $$j$$ labels each variant, $$U_j$$ is its **signed association score**, with the sign recording the direction of association, and $$w_j$$ is the **weight given to that variant**, often chosen so that rarer variants receive greater weight. The quantities $$Q_B$$ and $$Q_S$$ are then two different ways of combining those variant-level signals into one test for the whole set.

A burden statistic combines the signed scores first and then squares the result:

$$
Q_B=\left(\sum_{j=1}^{p}w_jU_j\right)^2.
$$

SKAT instead squares each weighted score before adding them:

$$
Q_S=\sum_{j=1}^{p}w_j^2U_j^2.
$$

The difference looks small, but it changes what kind of genetic signal the test can detect. Expanding the burden statistic gives

$$
Q_B
=
\sum_{j=1}^{p}w_j^2U_j^2
+
2\sum_{j<k}w_jw_kU_jU_k.
$$

The second term contains the cross-products between variants. When two variant scores point in the same direction, their product is positive and they reinforce one another. When they point in opposite directions, their product is negative and they cancel. A burden test therefore works best when the variants contributing to disease tend to act in the same direction.

SKAT removes those cross-products. Each variant contributes through $$U_j^2$$, so variants with opposite directions can both increase the statistic. This is useful when a set contains a mixture of risk variants, protective variants and variants with little or no effect.

SKAT-O arose because, in real sequencing studies, we usually do not know beforehand which of those two patterns is closer to the truth.

That question was also what drew me into rare-variant association methods. In rare disease and severe infection, patients can have similar phenotypes while carrying different candidate variants. A variant may occur only once, making single-marker association almost uninformative, while several such variants may converge on the same gene, protein system or pathway.

The statistical response is to move the unit of inference upwards, from individual variants to sets of variants. Aggregation changes the question being asked. Once variants are grouped, their frequencies, effect magnitudes, directions and functional relevance become part of the model.

I started systematically reviewing these methods in [EPFL](https://www.epfl.ch/en/) around 2019, with the work becoming a major commitment from 2021. The review eventually expanded from collapsing and burden tests into variance components, kernel methods, mixed models, quadratic forms and methods for combining evidence. By 2025, completing a comprehensive review was no longer the best use of research time since we had completed our disease discovery projects. The historical map remained useful, so I am sharing it here and following one mathematical path through it, from burden tests to kernels and ultimately SKAT-O.

[Download the full rare-variant association methods map (PDF)](/assets/pdf/20230502_assoc_test_lineage.pdf).

The horizontal axis is time; each coloured box represents a paper or method, while the connections trace methodological relationships rather than chronology alone.


## The signal may live above the variant

Suppose several patients have the same phenotype, but each carries a different rare variant. A single-marker association test has little to work with because a private allele may occur once. The absence of recurrence at one nucleotide does not imply the absence of shared biology. Different variants can damage the same gene, and different genes can perturb the same pathway. This is the motivation for collapsing or set-based analysis: move the unit of inference from one variant to a biologically meaningful collection of variants (Li and Leal, 2008; Povysil et al., 2019).

<img src="/images/variant_analysis/vsat_case_control.png" alt="Rare variants in cases and controls" style="width: 100%;">

_**Figure 1. Rare-variant association is not simply a matter of counting variants in cases and controls.** Different variants can contribute to the same biological process without recurring in the same individuals._


<img src="/images/variant_analysis/vsat_annotation.png" alt="Variant annotation and weighting" style="width: 100%;">

_**Figure 2. Each variant enters the analysis with its own biological and statistical properties.** Frequency, functional annotation, predicted consequence, effect direction and technical reliability can all affect how much evidence a variant should contribute._

That move recovers information, but it changes the statistical problem. Variants within a set are not interchangeable. They can differ in allele frequency, dosage, effect magnitude and direction. Some may be causal, some protective and many neutral.
Some of these properties can be measured or estimated, while others remain unknown. Population structure, relatedness and technical artefacts can also create apparent association if they are not handled correctly. The statistical problem is therefore to combine heterogeneous observations without assuming that they all behave in the same way.


## Start with the simplest collapse

For a gene or pathway containing $$p$$ qualifying variants, let $$G_{ij}\in\{0,1,2\}$$ be the minor-allele count for person $$i$$ at variant $$j$$. The simplest collapse replaces the entire genotype vector with a carrier indicator,

$$
C_i = \mathbb{1}\left(\sum_{j=1}^{p} G_{ij}>0\right).
$$

For a case-control study this gives a $$2\times2$$ table of carriers and non-carriers. If there are $$N$$ people, $$m$$ carriers in total and $$n_1$$ cases, then under the null hypothesis the number $$A$$ of carriers among cases has the conditional distribution

$$
A\mid N,m,n_1 \sim \operatorname{Hypergeometric}(N,m,n_1).
$$

Fisher's exact test is therefore a clean answer to a clean question: conditional on the margins, is the observed carrier imbalance more extreme than expected by chance?

The limitation is equally clear. A person carrying one variant and a person carrying several variants can both become $$C_i=1$$. A heterozygous and homozygous genotype can be treated identically. A variant seen only in cases and one seen in both groups can contribute to the same binary indicator. The test is not wrong. It simply discards information that may matter.

Early rare-variant methods made increasingly sophisticated choices about what to retain. Li and Leal's CMC method collapsed rare variants to recover power while retaining common variants in a multivariate test (Li and Leal, 2008). Madsen and Browning weighted variants according to frequency so that rarer alleles could contribute more strongly to an aggregate score (Madsen and Browning, 2009). These are burden-type ideas: several weak pieces of evidence are concentrated into a common direction.

## Burden tests assume a direction

The distinction between a burden test and SKAT is easiest to see through score statistics.

For a binary phenotype, first fit a null model containing the covariates but no genetic set,

$$
\operatorname{logit}\{\Pr(Y_i=1\mid X_i)\}=X_i^T\alpha.
$$

Let $$\hat{\mu}_i$$ be the fitted probability and $$r_i=Y_i-\hat{\mu}_i$$ the residual. With genotype matrix $$G$$, the vector of single-variant score contributions is

$$
U = G^T r.
$$

If $$w=(w_1,\ldots,w_p)^T$$ contains variant weights, a weighted burden statistic can be written

$$
Q_B=(w^T U)^2.
$$

This expression reveals the assumption. The signed variant scores are first projected onto one weighted direction and only then squared. Equivalently, the genetic effects are constrained to behave approximately like $$\beta_j\propto w_j\beta$$. When most causal variants act in the same direction, this concentration of evidence is efficient. When risk and protective effects coexist, or many variants are neutral, positive and negative contributions can cancel before the statistic is squared.

That is the problem highlighted by methods such as C-alpha (Neale et al., 2011), and it leads naturally to SKAT.

## SKAT squares before it sums

SKAT starts from a different model. Rather than forcing the variant effects onto one common direction, it treats them as heterogeneous random effects with mean zero and variance proportional to a variant-specific weight,

$$
E(\beta_j)=0,\qquad \operatorname{Var}(\beta_j)=\tau w_j^2.
$$

The null hypothesis is $$H_0:\tau=0$$. The corresponding variance-component score statistic is

$$
Q_S
=
U^T W^2 U
=
r^T G W^2 G^T r,
$$

where $$W=\operatorname{diag}(w_1,\ldots,w_p)$$. Equivalently,

$$
Q_S=\sum_{j=1}^{p} w_j^2 U_j^2.
$$

The contrast with a burden test is compact: **a burden test sums signed evidence and then squares; SKAT squares variant-level evidence and then sums**. Opposing effect directions can therefore both increase $$Q_S$$ instead of cancelling one another. That is why SKAT gains power when a set contains a mixture of risk, protective and null variants, while a burden test can remain better when most causal variants genuinely point in the same direction (Wu et al., 2011; Lee, Wu and Lin, 2012).

The same statistic has a kernel interpretation. Define

$$
K=G W^2 G^T.
$$

Then $$Q_S=r^T K r$$. The entry $$K_{ik}$$ measures weighted genetic similarity between people $$i$$ and $$k$$ across the variant set. SKAT asks whether phenotype residuals align with this genetic similarity more strongly than expected under the null. This connects rare-variant association testing to the earlier kernel-machine and mixed-model literature rather than making it an isolated genetics invention (Liu, Lin and Ghosh, 2007; Wu et al., 2011).

The null distribution is also informative. $$Q_S$$ is a quadratic form, so under $$H_0$$ it is represented by a mixture of one-degree-of-freedom chi-squared variables,

$$
Q_S \overset{H_0}{\sim}
\sum_{\ell=1}^{r}\lambda_\ell\chi^2_{1,\ell},
$$

where the $$\lambda_\ell$$ are eigenvalues determined by the weighted genotype structure after adjustment for the null model. This is why classical work on the distribution of quadratic forms appears in the historical map decades before sequencing studies (Davies, 1980).

Weights need their own interpretation. A common SKAT choice uses a beta-density function of minor-allele frequency, approximately $$w_j\propto\operatorname{Beta}(\mathrm{MAF}_j;1,25)$$, which gives greater weight to rarer alleles. That encodes an assumption about frequency. A pathogenicity score encodes a different assumption about functional consequence. Functional annotation can be used for filtering or alternative weighting, but rarity and pathogenicity are not interchangeable pieces of information.

## SKAT-O makes the assumption adaptive

Burden tests and SKAT are strongest under different genetic architectures. In practice, the architecture is usually the thing we do not know.
SKAT-O addresses this by considering a family of statistics between the two extremes,

$$
Q_\rho=(1-\rho)Q_S+\rho Q_B,
\qquad 0\leq\rho\leq1.
$$

At $$\rho=0$$ the statistic is SKAT. At $$\rho=1$$ it is the burden statistic. Intermediate values represent increasing coherence among the variant effects. Lee, Wu and Lin (2012) derived the optimal test over this family, and Lee et al. (2012) developed the unified small-sample case-control implementation commonly referred to as SKAT-O.

There is an important detail here. SKAT-O cannot simply calculate several ordinary $$p$$-values and report the smallest. The value of $$\rho$$ is selected using the data, so the minimum itself must be calibrated under the joint null distribution of the correlated tests. Conceptually, the final significance level is

$$
p_O=
\Pr_{H_0}
\left\{
\min_{\rho\in\Gamma} p_\rho
\leq
p_{\min}^{\mathrm{obs}}
\right\},
$$

for the grid $$\Gamma$$ of candidate $$\rho$$ values. The search over models is therefore part of the null calculation, not a free optimisation step.

Small samples introduce another distinction. Choosing a statistic that matches the genetic architecture does not guarantee that its asymptotic null approximation is accurate. Sparse binary data and very low minor-allele counts can produce poorly calibrated tests, which motivated small-sample corrections and later efficient resampling methods (Lee et al., 2012; Lee et al., 2016). Model choice and null calibration are separate problems.

## What we were testing

This was the practical setting that led me into the literature. In one dataset we several hundred cases and controls, with exome data filtered towards rare, plausibly functional variants. The biological hypothesis was that humans with similar severe phenotypes might carry different molecular defects that converge on a gene or pathway.

We compared simple contingency tests, regression, CMC-style collapsing and SKAT-family methods under different arrangements of rare variants. 
It would be a mistake to try to find just one configuration that produced a small $$p$$-value. 
Instead the problem requires multiple configurations: variants shared by several cases, variants private to individuals, overlap between cases and controls, multiple variants in the same person and different numbers of variants entering a set.

An early simulation mistake was particularly instructive. **Figure 1** showed an example dataset. The same type of data can be simulated in different ways to learn more about what the methods can and cannot achieve. Filling genotype columns in a convenient order unintentionally created shared variants when the question I meant to study involved private variants (i.e. mimicking a common variant versus unique variants). Rebuilding the genotype matrix changed the statistical problem even when the total number of variant observations looked similar. Total burden alone is therefore not a complete description of the signal. The geometry of who carries which variant matters.

After working through these alternatives, SKAT-O was the most defensible default for the architecture we expected. That is a narrower statement than saying it is universally the best test. If nearly all causal effects point in one direction, a burden test can be more powerful. If effects are highly heterogeneous, SKAT can be more powerful. SKAT-O is useful when that architecture is uncertain, because it pays a modest price for adapting between those regimes rather than fixing the answer in advance.

A significant set test establishes aggregate association under the specified set definition and model. It does not prove that every included variant is causal, or that the set itself is the biological mechanism.
The same logic becomes more demanding at pathway level. Aggregating genes can recover physiological convergence that is invisible at the variant level, which is precisely the problem addressed by later network-based work in genetically heterogeneous infectious disease (Zhang et al., 2021). But larger sets also admit more neutral variation. The definition of the set is therefore part of the statistical model, not merely a preprocessing choice.

## The map is a map of assumptions

The historical map became more useful to me once I stopped reading it as a chronology of named tests.
The older nodes are there because modern rare-variant methods inherit ideas from multivariate testing, quadratic forms, kernel machines, mixed models and methods for combining evidence. The genetics-specific branch then becomes easier to read: collapsing asks whether rare variants can be made visible by aggregation; weighted burden tests ask how much each variant should contribute; C-alpha and SKAT relax a common-effect direction; SKAT-O makes the choice between common and heterogeneous directions adaptive.

Each method is therefore a statement about where signal is expected to live.
A carrier-count Fisher test asks whether signal is visible in the proportion of people carrying any qualifying variant. A burden test asks whether variant scores align along one weighted direction. SKAT asks whether there is excess weighted score energy across several directions. SKAT-O asks which point between those models is best supported, while correcting for the fact that it searched.

The map includes methods like SAGE and REGENIE which have argueably produced the most popular results using GWAS. However, for rare human disease, the effects are harder to detect but can have larger impact and a potent phenotype.
At the same time, a shared phenotype does not require a shared nucleotide. The common object may be a gene, a protein complex, a pathway or a physiological process. Aggregation gives us a way to test that common object. The price is heterogeneity, and much of the history of rare-variant association testing is the history of learning how to model that heterogeneity without throwing away the signal.

## References

Davies, R. B. (1980). Algorithm AS 155: The distribution of a linear combination of $$\chi^2$$ random variables. *Applied Statistics*, 323-333.

Lee, S., Wu, M. C. and Lin, X. (2012). Optimal tests for rare variant effects in sequencing association studies. *Biostatistics*, 13(4), 762-775. <https://doi.org/10.1093/biostatistics/kxs014>

Lee, S., Emond, M. J., Bamshad, M. J., et al. (2012). Optimal unified approach for rare-variant association testing with application to small-sample case-control whole-exome sequencing studies. *The American Journal of Human Genetics*, 91(2), 224-237. <https://doi.org/10.1016/j.ajhg.2012.06.007>

Lee, S., Fuchsberger, C., Kim, S. and Scott, L. J. (2016). An efficient resampling method for calibrating single and gene-based rare variant association analysis in case-control studies. *Biostatistics*, 17(1), 1-15. <https://doi.org/10.1093/biostatistics/kxv033>

Li, B. and Leal, S. M. (2008). Methods for detecting associations with rare variants for common diseases: application to analysis of sequence data. *The American Journal of Human Genetics*, 83(3), 311-321. <https://doi.org/10.1016/j.ajhg.2008.06.024>

Liu, D., Lin, X. and Ghosh, D. (2007). Semiparametric regression of multidimensional genetic pathway data: least-squares kernel machines and linear mixed models. *Biometrics*, 63(4), 1079-1088. <https://doi.org/10.1111/j.1541-0420.2007.00799.x>

Madsen, B. E. and Browning, S. R. (2009). A groupwise association test for rare mutations using a weighted sum statistic. *PLoS Genetics*, 5(2), e1000384. <https://doi.org/10.1371/journal.pgen.1000384>

Neale, B. M., Rivas, M. A., Voight, B. F., et al. (2011). Testing for an unusual distribution of rare variants. *PLoS Genetics*, 7(3), e1001322. <https://doi.org/10.1371/journal.pgen.1001322>

Povysil, G., Petrovski, S., Hostyk, J., et al. (2019). Rare-variant collapsing analyses for complex traits: guidelines and applications. *Nature Reviews Genetics*, 20(12), 747-759. <https://doi.org/10.1038/s41576-019-0177-4>

Wu, M. C., Lee, S., Cai, T., Li, Y., Boehnke, M. and Lin, X. (2011). Rare-variant association testing for sequencing data with the Sequence Kernel Association Test. *The American Journal of Human Genetics*, 89(1), 82-93. <https://doi.org/10.1016/j.ajhg.2011.05.029>

Zhang, P., Cobat, A., Lee, Y.-S., et al. (2021). A computational approach for detecting physiological homogeneity in the midst of genetic heterogeneity. *The American Journal of Human Genetics*, 108(6), 1012-1025. <https://doi.org/10.1016/j.ajhg.2021.04.023>
