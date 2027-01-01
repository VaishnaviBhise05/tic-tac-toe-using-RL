# 🎮 Tic-Tac-Toe AI | Reinforcement Learning

An AI-powered Tic-Tac-Toe game that learns to play using **Q-Learning**, a Reinforcement Learning algorithm.

The agent improves its decision-making by playing multiple games against a random opponent and learning from rewards and penalties.

## ✨ Features

- 🤖 AI agent trained using Q-Learning.
- 🎯 Supports 4×4 and 6×6 boards.
- 🧠 Learns through trial and error.
- 🎲 Uses an epsilon-greedy strategy.
- 💾 Saves and loads trained Q-tables.
- 🎮 Play against the trained AI.

## 🔄 How It Works

```mermaid
flowchart TD
    A([Start]) --> B[Initialize Game Environment]
    B --> C[Initialize Q-Table]
    C --> D[Select Action using Epsilon-Greedy]
    D --> E[Make Move]
    E --> F[Get Reward and Next State]
    F --> G[Update Q-Table]
    G --> H{Game Over?}
    H -->|No| D
    H -->|Yes| I{Training Complete?}
    I -->|No| B
    I -->|Yes| J[Save Trained Q-Table]
    J --> K([Play Against AI])
```

## 🛠️ Technologies

- Python
- Jupyter Notebook
- Reinforcement Learning
- Q-Learning

## 🚀 Getting Started

**1. Clone the repository**

```bash
git clone https://github.com/YOUR_USERNAME/tic-tac-toe-rl-agent.git
```

**2. Install Jupyter Notebook**

```bash
pip install notebook
```

**3. Open the notebook**

```bash
jupyter notebook
```

**4. Run the project**

Open `tic_tac_toe_reinforcement_learning.ipynb` and execute the cells to train and play against the AI.

## 🧠 Learning Algorithm

The agent uses the Q-Learning update rule:

\[
Q(s,a) \leftarrow Q(s,a) + \alpha[r + \gamma \max Q(s',a') - Q(s,a)]
\]

It learns to select better moves by maximizing cumulative rewards.

## 📌 Board Configurations

| Board | Winning Condition |
|:---:|:---:|
| 4 × 4 | Connect 4 |
| 6 × 6 | Connect 6 |

## 🔮 Future Improvements

- Self-play training.
- Performance visualization.
- Improved learning efficiency.
- Deep Q-Learning implementation.

---

⭐ **If you find this project interesting, consider giving it a star!**

**Author:** YOUR NAME
