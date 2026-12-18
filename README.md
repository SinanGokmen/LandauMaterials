<p align="center">
  <img src="images/logo_dark.png" alt="LandauMaterials" width="560">
</p>

# LandauMaterials

**An AI-driven formulation platform for defense and aerospace materials.**

We want to reach the right material with fewer experiments. An engineer describes what they need in plain language ("an epoxy that bonds to aluminium and holds at 120 °C"), the system proposes a few formulations worth testing, and the lab results flow back into the system.

We are two students at Istanbul Technical University (ITU) and applied to TÜBİTAK's BiGG (1812) entrepreneurship program with this idea. This repository keeps the idea, our first experiment and our pitch materials in one place.

Website: [landaumaterials.github.io](https://landaumaterials.github.io)

<p align="center">
  <img src="images/one_pager.png" alt="One-page summary" width="900">
</p>

---

## The problem

- **R&D is slow and expensive.** Every candidate needs a sample, a cure cycle and a test. A single product can take months.
- **Knowledge lives in people.** Which component to use, and at what ratio, often comes down to experience. Old experiment data sits in scattered files.
- **Import dependence.** Some critical materials are imported. Existing software is mostly cloud-based, and defense companies cannot upload formulation data.

## What we are building

We think of the platform as a four-step loop:

1. **Target**: the engineer writes the properties they need (temperature, adhesion, viscosity, conductivity and so on).
2. **Agents + models**: formulation agents break the request into tasks. The numbers are predicted by models trained on measured data and simulation, not by the language model.
3. **Suggest**: 5–10 candidates, each with predicted properties and a confidence range.
4. **Test**: lab results come back into the system and the models are updated.

### Formulation agents

| Agent | Job |
|---|---|
| Component selection | Picks candidate resins, hardeners, fillers and additives |
| Ratio optimization | Tunes ratios with multi-objective / Bayesian optimization |
| Process | Suggests process conditions such as cure temperature and time |
| Critic | Checks suggestions against rules, safety and compatibility |
| Experiment planning | Chooses which experiment will teach us the most next round |

A local orchestrator LLM coordinates them. Its job is to understand the request, route the work and explain the result. Numeric prediction lives in separate models.

## Why an open, local model

In defense, data does not leave the building. So we aim to run open-weight models such as Qwen on the customer's own servers. We won't rely on a single method to adapt the model to the domain:

- **RAG**: retrieval from the company's own documents and lab records
- **LoRA / QLoRA**: fine-tuning with small adapters
- **Task adapters**: a separate adapter per agent
- **DPO**: alignment to engineers' preferences
- **RL (GRPO)**: reinforcement with verifiable targets
- **Continued pretraining**: further pretraining on materials literature

The idea behind LoRA is simple: freeze the main weight matrix and add two small matrices next to it.

```
W = W₀ + (α / r) · B · A        r = 16, α = 32
```

This lets us adapt the model to a task by training only about 1% of its parameters.

## First experiment: QLoRA on NASA outgassing data

We ran a small experiment to see whether the idea holds up.

- **Model:** Qwen2.5-1.5B, QLoRA (r=16, α=32, 1.18% of parameters trained)
- **Data:** NASA's public outgassing (vacuum outgassing) database
- **Hardware:** a single RTX 4050 laptop GPU (6 GB), about 52 minutes of training
- **Task:** given a material and its conditions, return TML / CVCM values and a pass/fail call in the right format

| Test | Base model | After LoRA |
|---|---|---|
| Unseen patterns (n=200), exact match | 7.5% | 72.5% |
| Hand-written questions (n=30) | – | 83.3% |

Seeing this gap with a small model on an ordinary laptop was encouraging. For the real work we plan to train larger models on rented H100 GPUs.

## Focus materials

Phase 1:
- Structural adhesives (epoxy, acrylic)
- Composite resins (carbon/glass fiber matrices)

Phase 2:
- Battery electrolytes (conductivity, thermal stability)
- Functional coatings such as radar-absorbing coatings

Energetic materials (explosives, propellants) are out of scope.

## Competitors and how we differ

Citrine Informatics, Uncountable, Albert Invent, Polymerize and ExoMatter are strong companies in this space. Most focus on general chemicals and consumer products and run in the cloud.

What sets us apart:
- **Defense and aerospace focus**: harsh conditions such as high temperature, fatigue and vacuum
- **Runs inside the company**: on the customer's own servers, data never leaves
- **Physics-informed prediction**: simulation support for reliable results from little data
- **Local**: close to the Turkish defense supply chain

## Business model

1. **Pilot R&D projects**: first revenue and real experiment data
2. **Annual software license**: on-premise, per user
3. **Custom model**: a model trained on the customer's own data

## 12-month plan

| Period | Focus |
|---|---|
| Months 1–3 | Data and first model: NASA open data, literature agent, company interviews |
| Months 4–8 | Lab loop: formulation agents, two rounds of experiments, first pilot |
| Months 9–12 | Productization: on-premise release, first license, first battery model |

## Files

- [`posters/LandauMaterials_Pitch_Deck.pdf`](posters/LandauMaterials_Pitch_Deck.pdf): pitch deck (10 slides)
- [`posters/LandauMaterials_One_Pager.pdf`](posters/LandauMaterials_One_Pager.pdf): one-page summary
- [`images/`](images/): logo and summary images

## Team

**Sinan Gökmen**, Co-founder · Chemistry, ITU
Modeling and AI. Adhesive R&D internship, AI + Monte Carlo simulations, graph-theory-based mass spectrum prediction ([ChemiGraph](https://github.com/SinanGokmen/chemigraph)).

**Efe Demirel**, Co-founder · Aerospace Engineering, ITU
Platform requirements, testing and optimization. AI-assisted design and optimization, bird-strike work on additively manufactured lattice leading edges.

Contact: gokmens23@itu.edu.tr
