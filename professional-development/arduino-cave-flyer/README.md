# Arduino Cave Flyer: A Neural Network That Learns on a Microcontroller

**[Read the Story](https://medium.com/@pliu27/i-gave-up-netflix-for-one-night-and-taught-an-arduino-to-fly-b52c9ae6154c)** · **[Watch the Trained Run](https://youtu.be/k4JVx-6uTFk)** · **[Code](https://github.com/peterliu973/arduino-projects/tree/main/cave-flyer-nn)**

## Abstract

**Background and Motivation:** Machine learning usually means GPUs, cloud servers, and models measured in billions of parameters. This project goes to the other extreme: can a neural network learn a task in real time on an Arduino Uno, a microcontroller with 2 KB of memory? The task is a side-scrolling cave game, and the network learns it the way a person might, by watching someone play.

**Methodology:** The game runs on an Uno-compatible board with a 128×64 OLED screen, a 4-digit display, a rotary dial, a buzzer, LEDs, and a light sensor. The player flies the ship by raising and lowering a hand over the sensor, while the cave scrolls in time with music: either a song playing on a phone, synced to its tempo, or Auld Lang Syne played on the buzzer. A small neural network with 4 inputs, 6 hidden units, and 1 output (37 weights, 148 bytes) learns to fly by **imitation**. Its inputs are the height of the cave's center at four points, from half a beat behind the ship to one beat ahead, and its output is the height to fly at. On every frame of a human run, the network makes its own guess, compares it with where the player's ship actually is, and takes one step of **backpropagation on the board itself**. Frames just after a crash are skipped, and the hidden units use `x / (1 + |x|)` as a cheap activation function. The network is deliberately never shown the ship's own height: with it, the network could score well in training by learning "stay where you are" and never learn to steer. The weights are saved to EEPROM after each run, so the training survives being unplugged.

**Results:** On the 110-gate Auld Lang Syne cave, the untrained co-pilot cleared 68 gates with a best streak of 15. During a human run, the network's guesses were about 4 pixels from the player's ship on average. After training, the co-pilot flew the full cave on its own: **110 of 110 gates, with a best streak of 110**.

**Implications:** Useful learning does not require large models or big hardware. A carefully chosen input representation, a cheap activation function, and online training let a 37-weight network pick up a human skill on a hobbyist microcontroller. The design choice that mattered most, hiding the ship's own position so the network cannot take a shortcut, is the same kind of leakage problem that shows up in much larger models.

| Co-pilot, untrained | Me flying, co-pilot learning | Co-pilot, trained |
| --- | --- | --- |
| <img src="untrained.png" alt="Results screen: 68 of 110 gates" width="250"> | <img src="training.png" alt="Results screen: 91 of 110 gates" width="250"> | <img src="trained.png" alt="Results screen: 110 of 110 gates" width="250"> |
| 68 gates, best streak 15 | 91 gates, best streak 25 | 110 gates, best streak 110 |
| [Watch the untrained run](https://youtu.be/PiwG0t92ZZM) | [Watch the training run](https://youtu.be/zQOFenQh5ac) | [Watch the trained run](https://youtu.be/k4JVx-6uTFk) |

<p align="center">
  <em>Results screens from three runs of the 110-gate Auld Lang Syne cave. The 4-digit display shows the current streak.</em>
</p>

Built with the HERO board and parts from the 30 Days Lost in Space kit, in one evening with Claude. Wiring, setup, and settings are in the [project README](https://github.com/peterliu973/arduino-projects/tree/main/cave-flyer-nn).
