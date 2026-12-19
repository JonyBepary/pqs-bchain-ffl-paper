# PQS-Bchain-FFL

## A Blockchain Framework for Federated Learning with Post-Quantum Authentication and Contribution-Based Rewards

**Sohel Ahmed Joni** · **Rabiul Rahat** · **Nishat Tasnin** · **Sorna Das** · **Saria Alam** · **Humayra Ahmed**

[Bangladesh University of Business and Technology](https://www.bubt.edu.bd/), Dhaka, Bangladesh

[Overview](#overview) · [Data and code](#data-and-code) · [Author profiles](#author-profiles)

---

## Overview

Why might a participant in federated learning receive no payment even when their model update earns a positive score? A ledger that records only the final amount leaves the participant unable to tell whether rounding, an eligibility rule or a payment error explains the result.

PQS-Bchain-FFL links each payment to a signed record of the training run, contribution scores and payment terms. Three parties authenticate the record with ML-DSA-65 signatures. Before releasing funds, the contract checks that each client’s median reported score matches the approved record. Participants can then trace how the contract converted their scores into whole credits.

The study examines two questions separately. Did the scoring procedure reward useful updates? Did the blockchain distribute credits according to the approved scores? A participant can verify the payment calculation and still have grounds to dispute the score.

## Data and Code

The manuscript PDF and supplementary archives are private. Reviewers may request access through the corresponding author or the journal’s editorial office. Please include **PQS-Bchain-FFL** in the request.

| Research material | What reviewers can check |
| --- | --- |
| Training report, archived results and analysis scripts | Comparisons across MNIST, CIFAR-10 and IMDB |
| Go implementation and recorded receipts | How approved scores translate into individual payments |
| Network tests and measurement logs | Agreement across ten local nodes and the time required to commit payments |
| Lean 4 specifications and proofs | Assumptions behind the voting thresholds and payment arithmetic |

The replay uses archived contribution scores. Repeating the original training requires the simulator and its inputs.

## Author Profiles

| Author | Research identifiers and publications |
| --- | --- |
| [Sohel Ahmed Joni](https://deepgi-lab.github.io/team/sohel-ahmed-joni) | [ORCID](https://orcid.org/0009-0007-3020-4724) · [Google Scholar](https://scholar.google.com/citations?user=1Ky6kj0AAAAJ&hl=en) |
| [Rabiul Rahat](https://deepgi-lab.github.io/team/rabiul-rahat) | [ORCID](https://orcid.org/0009-0009-1130-1742) · [Google Scholar](https://scholar.google.com/citations?user=wlILE8sAAAAJ&hl=en) |
| [Nishat Tasnin](https://deepgi-lab.github.io/team/nishat-tasnin) | [ORCID](https://orcid.org/0009-0002-8951-5301) · [Google Scholar](https://scholar.google.com/citations?user=ynEJEjUAAAAJ&hl=en) |

[DeepGI Lab](https://deepgi-lab.github.io/) · [Lab publications on ResearchGate](https://www.researchgate.net/lab/DeepGI-Lab-Partho-Ghose)
