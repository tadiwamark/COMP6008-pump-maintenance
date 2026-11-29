# Uncertainty-aware maintenance of redundant cooling-water pumps

COMP6008 Reinforcement Learning, Curtin University Dubai. A Barakah-inspired study of when to inspect, maintain or keep running four redundant cooling water pumps (two divisions of two, as in the APR1400 design) with hidden wear. It uses value iteration, tabular Q-learning, Double DQN and PPO.

Every model parameter is derived from public real-world data: XJTU-SY bearing run-to-failure tests, Salem nuclear plant pump maintenance records, published pump repair costs and the IEA/NEA projected cost of nuclear power. None of it is Barakah plant data. The notebook's data section shows each derivation, and section 12 lists the sources.

## Run on Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tadiwamark/COMP6008-pump-maintenance/blob/main/COMP6008_pump_maintenance.ipynb)

Open the notebook with the badge, then run all cells. The first setup cell downloads this repository, including `data/` and `results/`, so nothing has to be uploaded.

## Run locally

```
pip install -r requirements.txt
jupyter notebook COMP6008_pump_maintenance.ipynb
```

Then run all cells. With `QUICK_MODE = True` the notebook loads the saved results from `results/` instead of retraining. Set it to `False` to retrain everything from scratch (about 14 hours on one CPU core).

## Contents

- `COMP6008_pump_maintenance.ipynb`: data section, environment, Bayes filter, baselines, agents, experiments and figures
- `data/`: XJTU-SY bearing vibration features (CC BY 4.0, see `data/README.md`)
- `requirements.txt`: tested library versions
- `results/`: saved training runs, evaluations and report figures
