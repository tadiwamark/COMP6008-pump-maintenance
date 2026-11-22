# Uncertainty-aware maintenance of redundant cooling-water pumps

COMP6008 Reinforcement Learning, Curtin University Dubai. A Barakah-inspired study of when to inspect, maintain or keep running three redundant pumps with hidden wear, using value iteration, tabular Q-learning, Double DQN and PPO.

All plant numbers are synthetic engineering assumptions, not Barakah data.

## Run on Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tadiwamark/COMP6008-pump-maintenance/blob/main/COMP6008_pump_maintenance.ipynb)

Open the notebook with the badge, then run all cells. The first setup cell downloads this repository, including `results/`, so nothing has to be uploaded.

## Run locally

```
pip install -r requirements.txt
jupyter notebook COMP6008_pump_maintenance.ipynb
```

Then run all cells. With `QUICK_MODE = True` the notebook loads the saved results from `results/` instead of retraining. Set it to `False` to retrain everything from scratch.

## Contents

- `COMP6008_pump_maintenance.ipynb`: environment, Bayes filter, baselines, agents, experiments and figures
- `requirements.txt`: tested library versions
- `results/`: saved training runs, evaluations and report figures
