---
title: 'Adversarial training of LLMs'
description: 'Kaggle Pokemon TCG AI competition'
pubDate: '2026-10-08'
abstract: "Large lanauge models needs a large volume of data for training. Moreover, the quality of those data is known to be crucial to the final performance. The success of LLMs in math and programming is because of it's easily verifiable rewards, therefore the model can generate it's own data, and the external tool only evaluated whether the data is correct or not. This project aims to take it a step further, we still want the LLM to generate it's data, but it should be actively punished when the generate data are bad, so the model should learn how to generate the good data for it's own training. This project combines reinforcement learning and game theory, which are a topic I have studied extensively so far, and training of the LLMs."
---

### December 7, 2026
As a first step in this project, I have looked into Prover-verifier games, where two models are training co-jointly. The prover is either helpful or sneaky. The verifier is trying to distinguish two types of provers, either sneaky or helpful. The helpful is trying to give some truthful information, while sneaky is trying to give some non-truthful information that sounds as truthful. You train them in this fashion: Prover generate traces based on it's role, the verifier is trying to distinguish them, if it does it right it gets positive reward, if not th eprover gets positive reward. Like this you train them jointly. There are few things, like the verifier also getting older traces, to avoid overfitting, which may happen in the GAN scenario.

So far I have started with artificial exmaples, where the prover and verifier gets some logical rules, and they need to deduct something out of them. The sneaky prover is intentionally making a mistake (because it may not even know some of the rules), while verifier is trying to say whether the prove was correct or not. I do this setting to avoid the possible part where the sneaky prover actually knows the correct approach, but it intentionally hides it. 

Sol is creating the codebase for me on the cluster right now. I am surprised by this, because the codebase itself would take me weeks, now I have a workign  (albeit pretty bad) prototype in less than hour.