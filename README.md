# Imitation-Learning-and-Reinforcement-Learning
An implementation of Behavioral Cloning (Imitation Learning) and Deep Q-Networks (DQN) with Convolutional Neural Networks (CNN) to autonomously navigate the OpenAI Gym CarRacing environment.

Here is a short description you can use for your GitHub repository profile or project list, followed by a complete, professional `README.md` tailored to your project.

---

## 📝 GitHub Repository Short Description

> **CarRacing-AI:** An implementation of Behavioral Cloning (Imitation Learning) and Deep Q-Networks (DQN) with Convolutional Neural Networks (CNN) to autonomously navigate the OpenAI Gym CarRacing environment.

---

## 📖 README.md

```markdown
# CarRacing AI: Imitation Learning & Reinforcement Learning

This project implements and evaluates two distinct approaches—**Imitation Learning (Behavioral Cloning)** and **Reinforcement Learning (Deep Q-Networks)**—to train an autonomous driving agent in the OpenAI Gym `CarRacing-v2` control task environment. 

The project leverages **Convolutional Neural Networks (CNNs)** built in PyTorch to process visual state inputs (pixel frames) and map them directly to driving controls.

---

## 🚀 Features

* **Behavioral Cloning (IL):** Collects expert human driving datasets to train a CNN policy via supervised learning. Includes history-stacking ($N \in \{1, 3, 5\}$ frames) to handle temporal dependencies and temporal context.
* **Deep Q-Networks (RL):** Implements a standard DQN architecture using $\epsilon$-greedy exploration, an experience replay buffer with FIFO capacity constraints, and a target network to stabilize training.
* **Optimized Exploration & Frame Skipping:** Employs customized action-sampling weights (biasing toward straight/acceleration) and frame skipping to accelerate agent learning in sparse reward landscapes.
* **Performance Monitoring:** Integrates TensorBoard logging for real-time tracking of training losses, validation metrics, and episodic rewards.


## ⚙️ Setup and Installation

### Prerequisites

* Python 3.11
* An active Anaconda or Miniconda installation

### Environment Setup

1. Clone the repository:
```bash
git clone [https://github.com/yourusername/CarRacing-AI.git](https://github.com/yourusername/CarRacing-AI.git)
cd CarRacing-AI

```


2. Create and activate the conda environment:
```bash
conda create --name lab python=3.11.15 -y
conda activate lab

```


3. Install the required dependencies:
```bash
pip install -r requirements.txt

```



---

## 🕹️ Usage

### 1. Imitation Learning (Behavioral Cloning)

* **Data Collection:** Collect at least 10,000 expert driving samples by running the manual driving script. Press one key at a time (`Up/Down/Left/Right`).
```bash
python drive_manually.py --collect_data

```


* **Training:** Train the behavioral cloning network using your collected data.
```bash
python imitation_learning/train.py

```


* **Evaluation:** Test your trained agent over 15 evaluation episodes:
```bash
python imitation_learning/test.py

```



### 2. Reinforcement Learning (DQN)

* **Sanity Check (CartPole):** Verify your core DQN logic quickly on a low-dimensional environment:
```bash
python reinforcement_learning/train_cartpole.py

```


* **CarRacing Training:** Train the CNN-based DQN agent on the racing track.
```bash
python reinforcement_learning/train_carracing.py

```



### 📊 Monitoring Training Progress

Launch TensorBoard to track optimization performance, learning curves, and reward distributions:

```bash
tensorboard --logdir=path/to/log-directory --port=6006

```

Open `http://localhost:6006` in your web browser.

---



### Deep Q-Networks

* **Baseline DQN:** Struggles initially due to high visual sample complexity and uniform action exploration.
* **Optimized DQN:** Incorporating skewed exploration probabilities (accelerating over uniform random patterns) and frame skipping reduces required CPU/GPU compute time drastically.

---
