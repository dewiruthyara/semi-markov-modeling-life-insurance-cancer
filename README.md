# Term-Life Insurance Modeling for Cancer Risk | Semi-Markov Processes

## 1. Project Overview

This project focuses on developing a mathematical model of term-life insurance for cancer risk using a **Semi-Markov Processes** approach. The model incorporates health status transitions and survival duration (sojourn time) to estimate insurance premiums that reflect the mortality risk associated with cancer.

The study considers three health states: healthy, diagnosed with cancer, and dead. By incorporating the time elapsed since cancer diagnosis, the model captures changes in mortality risk over time and provides a more flexible actuarial framework for insurance premium calculations.

### Problem Statement

Individuals diagnosed with cancer may face difficulties accessing life insurance due to their increased mortality risk. However, assessing cancer survivors using the same risk assumptions as newly diagnosed patients may result in unfair premium calculations, particularly when mortality risk decreases as survival time increases.

Traditional Markov models may not fully capture this time-dependent behavior because they do not explicitly account for the duration spent in a particular state.

Therefore, a more flexible modeling approach is needed to incorporate both the age at cancer diagnosis and the duration since diagnosis when estimating mortality risk and insurance premiums.

### Objectives

- Develop a mathematical model of term-life insurance for cancer risk using Semi-Markov Processes.
- Construct a three-state health transition model consisting of healthy, ill, and dead states.
- Estimate transition intensities using Maximum Likelihood Estimation (MLE) and Generalized Additive Models (GAM).
- Analyze cancer survival patterns based on age at diagnosis and sojourn time.
- Formulate expected present values (EPV) of insurance benefits and calculate net insurance premiums.
- Evaluate the effects of entry age, survival duration, coverage period, and interest rate on insurance premiums.
- Explore the actuarial implications of the *right to be forgotten* principle for cancer survivors.

## 2. Data Source

The study uses secondary data obtained from the following sources:

**1. Belgian Cancer Registry (BCR)**

Cancer incidence and mortality data were obtained from the study by Soetewey et al. [8], based on Belgian Cancer Registry records covering 2004–2018, with follow-up observations through 2020.

[Belgian Cancer Registry](https://kankerregister.org/)

**2. Statbel (Statistics Belgium)**

Population mortality data were obtained from the Belgian population mortality tables published by Statbel. The 2011 mortality table was used to estimate exposure to risk among healthy individuals.

[Statbel – Statistics Belgium](https://statbel.fgov.be/)

### Dataset Description

The analysis focuses on **female breast cancer patients** and uses aggregated data according to age at diagnosis.

The cancer registry data include:

- **Age Groups:** 20–34, 35–49, and 50–69 years.
- **New Cancer Cases:** Number of newly diagnosed breast cancer patients.
- **Cancer Deaths:** Number of deaths recorded during the follow-up period.
- **Follow-up Information:** Patients lost during follow-up and survival observations.
- **5-Year Relative Survival:** Relative survival rates according to age at diagnosis.

The breast cancer dataset contains the following aggregated records:

| Age at Diagnosis | New Cases | Deaths |
|---|---:|---:|
| 20–34 | 2,685 | 423 |
| 35–49 | 29,007 | 3,419 |
| 50–69 | 73,435 | 12,730 |

The study also uses Belgian female population and mortality data for individuals aged 20–69 years to estimate exposure to risk in the healthy state.

## 3. Analysis Workflow

The research was conducted through the following steps:

1. **Literature Review & Model Development**  
   Reviewed probability theory, stochastic processes, Markov chains, Markov Renewal Processes, Semi-Markov Processes, and actuarial mathematics to establish the theoretical foundation of the model.

2. **Health State Transition Modeling**  
   Constructed a continuous-time, discrete-state model consisting of three health states:
   - Healthy (H)
   - Ill / Diagnosed with Cancer (I)
   - Dead (D)

   The model considers three possible transitions: healthy to ill, healthy to dead, and ill to dead. Semi-Markov Processes are specifically applied to the transition from ill to dead to incorporate sojourn time.

3. **Data Preparation & Risk Exposure Calculation**  
   Processed breast cancer incidence and mortality data from the Belgian Cancer Registry and population mortality data from Statbel. Risk exposure for healthy individuals was calculated using Microsoft Excel 365.

4. **Transition Intensity Estimation (MLE)**  
   Estimated transition intensities using Maximum Likelihood Estimation (MLE), based on the number of transitions and total exposure to risk.

5. **Generalized Additive Model (GAM)**  
   Applied GAM to obtain smooth transition intensity estimates across continuous age intervals and to model the relationship between mortality intensity, age at diagnosis, and sojourn time.

6. **Survival Analysis**  
   Incorporated 5-Year Relative Survival data to estimate excess mortality associated with cancer and examine how mortality risk changes over time following diagnosis.

7. **Insurance Benefit & Premium Formulation**  
   Developed expected present value (EPV) formulations for three benefit components:
   - Lump-sum benefit upon cancer diagnosis.
   - Death benefit following cancer diagnosis.
   - Death benefit for individuals who die directly from the healthy state.

   Net single premiums and annual premiums were calculated using the actuarial equivalence principle.

8. **Numerical Simulation & Sensitivity Analysis**  
   Conducted numerical simulations to evaluate premium variations based on entry age, cancer survival duration, diagnosis benefit proportion, coverage period, and interest rate.

## 4. Model & Numerical Simulation

### Health State Transition Model

The model represents individual health conditions through three states: healthy, ill, and dead.

The transition structure is defined as follows:

- **Healthy → Ill:** Transition occurs when an individual is diagnosed with cancer for the first time.
- **Healthy → Dead:** Represents mortality from causes other than cancer diagnosis.
- **Ill → Dead:** Represents mortality following cancer diagnosis, modeled using Semi-Markov Processes.

The model assumes one-way transitions, meaning that individuals diagnosed with cancer cannot return to the healthy state.

### Premium Calculation

The insurance product provides financial protection through a lump-sum benefit upon cancer diagnosis and a death benefit payable to beneficiaries.

Two premium payment schemes are evaluated:

- **Net Single Premium:** A one-time payment based on the expected present value of total insurance benefits.
- **Net Annual Premium:** Periodic payments calculated based on the expected present value of benefits and premiums, considering the probability that the policyholder remains healthy.

The calculations follow the actuarial equivalence principle, ensuring that the expected present value of premiums equals the expected present value of benefits.

### Simulation Parameters

The main numerical simulation uses the following assumptions:

| Parameter | Value |
|---|---|
| Coverage Period | 20 years |
| Continuous Interest Rate | 5% per year |
| Cancer Diagnosis Benefit Proportion (α) | 0.3 |
| Entry Age | 20–50 years |
| Health States | Healthy, Ill, Dead |

## 5. Key Findings & Insights

**1. Entry Age Has a Significant Impact on Insurance Premiums**

The total expected present value (EPV) of insurance benefits increases with entry age, following a monotonically increasing and convex pattern. This indicates that insurance premiums become increasingly expensive as individuals enter the policy at older ages due to higher transition and mortality risks.

**2. Benefit Components Change Across Entry Ages**

At younger entry ages, the benefit component associated with cancer diagnosis contributes more significantly to the total EPV. At older entry ages, the death benefit following cancer diagnosis becomes increasingly dominant.

This reflects a shift in the composition of actuarial risk as entry age increases.

**3. Longer Survival After Cancer Diagnosis Reduces Mortality Risk**

The estimated excess mortality intensity decreases as the time since cancer diagnosis increases. This pattern indicates a **Decreasing Hazard Rate (DHR)**, meaning that cancer-related mortality risk tends to decline as patients survive longer after diagnosis.

This finding highlights the importance of incorporating sojourn time into insurance risk assessment rather than relying solely on the initial diagnosis.

**4. Annual Premiums Are More Sensitive to Entry Age**

Annual premium rates increase more sharply with entry age compared to single premiums. This occurs because older policyholders have higher expected claims and fewer remaining premium payment periods.

**5. Single Premiums Are More Actuarially Efficient**

Although annual premiums have smaller individual payment amounts, their cumulative payments throughout the coverage period are higher than the corresponding single premium. This difference becomes more pronounced at older entry ages.

**6. Premiums Are Sensitive to Insurance Contract Parameters**

The sensitivity analysis reveals three important relationships:

- Increasing the proportion of the cancer diagnosis benefit increases both annual and single premiums.
- Extending the coverage period results in higher premiums due to longer exposure to insurance risks.
- Increasing the interest rate reduces the required premiums because the present value of future benefits becomes smaller.

These findings demonstrate how insurance contract design and actuarial assumptions influence premium calculations.

### Research Implications

The decreasing mortality risk observed among longer-term cancer survivors provides an actuarial basis for considering the **right to be forgotten** principle.

This principle is particularly relevant to improving fairness in insurance access by recognizing that cancer survivors who have remained in remission or survived for an extended period may no longer have the same mortality risk as individuals recently diagnosed with cancer.

## 6. Tools & Technologies

- **Microsoft Excel:** Data preparation, population mortality data processing, and risk exposure calculations.
- **Python:** Transition intensity estimation, Generalized Additive Model (GAM) implementation, numerical simulations, and insurance premium calculations.
- **Statistical & Actuarial Methods:** Maximum Likelihood Estimation (MLE), survival analysis, Semi-Markov Processes, and the actuarial equivalence principle.

---

*This research was conducted as part of an undergraduate thesis in Mathematics at Universitas Diponegoro, demonstrating the application of stochastic processes, statistical modeling, survival analysis, and actuarial mathematics in developing a term-life insurance model for cancer risk.*
