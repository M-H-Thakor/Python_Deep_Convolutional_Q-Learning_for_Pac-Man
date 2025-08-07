# 🟡 Deep Convolutional Q-Learning for Pac-Man

This project implements a **Deep Convolutional Q-Network (DQN)** to train an agent to play **Ms. Pac-Man** using PyTorch and Gymnasium. The model uses a convolutional neural network to process image frames from the environment and output actions to navigate through the game intelligently.

---

## 🧠 Key Features

- 🎮 **Game Environment**: `MsPacman-v0` from OpenAI Gym using ALE emulator.
- 🧠 **CNN-Based Q-Network**: Processes image inputs to determine optimal moves.
- 🧠 **Experience Replay**: Stores past game frames to learn more efficiently.
- 🔁 **Target Network Updates**: Stabilizes training using a separate target model.
- 🎯 **Epsilon-Greedy Strategy**: Balances exploration and exploitation.

---

## 📽 Demo Video

> Watch the trained agent play Ms. Pac-Man!

[![Pac-Man Demo](pacman_demo_video.mp4)](pacman_demo_video.mp4)

---

## 🛠 Requirements

Install the necessary packages using pip:

```bash
pip install gymnasium[atari,accept-rom-license] torch torchvision imageio numpy pillow

```
---

## ✅ How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/Deep_Conv_Q_Learning_PacMan.git
   cd Deep_Conv_Q_Learning_PacMan

   ```

2. Install the dependencies:
   ```bash
   pip install gymnasium[box2d] torch numpy imageio ale-py IPython
   ```

3. Run the main script:
   ```bash
     python my_deep_convolutional_q_learning_for_pac_man.py
   ```

4. After training, the model's gameplay is saved as `pacman_demo_video.mp4`.

---

## 📊 Sample Output

```
Episode 100    Average Score: 110.50
Episode 200    Average Score: 245.30
Episode 300    Average Score: 522.10
Environment solved in 270 episodes!    Average Score: 520.12
```

---

## 🧠 Network Architecture

- 4 Convolutional Layers with Batch Normalization:
  - Conv1: 3 → 32 filters, 8x8 kernel, stride 4  
  - Conv2: 32 → 64 filters, 4x4 kernel, stride 2  
  - Conv3: 64 → 64 filters, 3x3 kernel, stride 1  
  - Conv4: 64 → 128 filters, 3x3 kernel, stride 1  
- Fully Connected Layers:
  - Flatten → 512 → 256 → Action Output (based on action space size)
- Activation: ReLU used throughout

---

## 🗂 File Overview

- `my_deep_convolutional_q_learning_for_pac_man_partial_code.py` — Main training and evaluation script for the Pac-Man agent.  
- `pacman_demo_video.mp4` — A sample video showcasing the trained agent's gameplay.  
- `checkpoint.pth` — Trained model weights saved during training (generated if performance criteria is met).  

---

## 🎯 Learning Objective

This project aims to demonstrate how deep reinforcement learning, specifically **Deep Convolutional Q-Learning**, can be applied to classic arcade games.  
The agent learns to play **Ms. Pac-Man** using raw visual inputs through CNNs, mastering navigation and survival strategies by maximizing long-term rewards.

---

## 📄 License

This project is open-source and available under the MIT License.  
See the [LICENSE](LICENSE) file for more information.
