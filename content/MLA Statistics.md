---
tags: [OSCE]
title: MLA Statistics
date: 2023-09-27
date modified: Thursday, November 26th 2026, 1:52:01 pm
date created: Thursday, November 26th 2026, 12:05:31 pm
---

| Test             | Normal          | Non-parametric       |
| ---------------- | --------------- | -------------------- |
| Correlation      | Pearson         | Spearman             |
| Two indp. groups | Unpaired t-test | Man-Whitney U test   |
| Paired data      | Paired t-test   | Wilcoxon signed rank |
| Categorical      | Chi-squared*    |                      |
\* Fisher's if numbers are small


---

### Risk Ratios and NNT

$$
NNT = \frac{1}{aRR}
$$
(absolute risk ratio)

To calculate aRR: 

Experimental event rate = # of outcome with intervention $\div$ total # with intervention
Control even rate = # of outcome with control $\div$ total with control

$$
aRR = \lvert{ERR - CER}\rvert
$$
The relative risk ratio can be calculated:
$$
rRR = \frac{EER}{CER}
$$

### Odds

> [!NOTE] Risk vs. Odds
>
>- **Risk** is the proportion of the group that experiences the event out of all people at risk.
>- **Odds** compares the likelihood of the event happening to the likelihood of it not happening.

##### Positive Likelihood ratio

How much the odds of the disease increase when a test is positive

$$
pLR = \frac{\text{sensitivity}}{(1 - \text{specificity})}
$$

---

### Confusion matrix

|                      |             **Truth**              |                                    |                            |
| :------------------- | :--------------------------------: | :--------------------------------: | -------------------------- |
| **Classification**   |           Positive ($O$)           |        Negative ($\bar{O}$)        |                            |
| Positive ($P$)       |               $p_A$                |               $p_B$                | PPV$=\frac{p_A}{p_A+p_B}$  |
| Negative ($\bar{P}$) |               $p_C$                |               $p_D$                | NPV $=\frac{p_D}{p_C+p_D}$ |
|                      | sens $= \frac{p_{A}}{p_{A}+p_{C}}$ | spec $= \frac{p_{D}}{p_{B}+p_{D}}$ |                            |

**Truly positive**
$p_A$ True positives 
$p_C$ False negatives


**Truly negative**
$p_B$ False positives
$p_D$ True negatives 

##### Sensitivity
*aka recall, true positive rate*
The proportion of true positives vs total people who test positive - the ability to correctly identify individuals with the disease.
$$
P(P|O) = \frac{p_{TP}}{p_{TP}+p_{FN}}
$$
##### Specificity
*aka selectivity, or true negative rate*
Ability to correctly identify individuals without the disease. Opposite of above - ratio of true negatives to total negatives: 
$$
P(\bar{P}|\bar{O}) = \frac{p_{TN}}{p_{FP}+p_{TN}}
$$

##### Positive Predicted Value
*aka precision*
The probability that the outcome is truly positive given a positive classification 
$$
P(O|P)=\frac{p_{TP}}{p_{TP}+p_{FP}}
$$

##### Negative Predicted Value
The probability that the outcome is truly negative given a positive classification 
$$
P(\bar{O}|\bar{P})=\frac{p_{TN}}{p_{FN}+p_{{TN}}}
$$


##### Outcome Prevalence 
The prevalence of the outcome is:

$$
P(O) = P(O \cap P) + P(O \cap \bar{P}) = \frac{p_{TP}+p_{FN}}{p_{TP}+p_{FP}+p_{FN}+p_{TN}}
$$

Proportion of all cases out of total. Prevalence is another word for risk or proportion. It tells us the fraction of the population of interest who have the outcome.

##### Accuracy
The accuracy is the proportion of correctly identified individuals:
$$
P(\mbox{correct classification}) = P(P \cap O) + P(\bar{P} \cap \bar{O}) = \frac{p_{TP} + p_{TN}}{p_{TP}+p_{FP}+p_{FN}+p_{TN}}
$$

This quantity is less used in medical settings but is commonly used elsewhere. 



****

