Monty Hall: Cash or Bust Visualizer

A high-fidelity, interactive visualization of the Monty Hall problem designed with a clean, game-show aesthetic. This project replaces cartoon-style visuals with a professional interface focused on statistical insight, user interaction, and clear outcome analysis. A high-speed Turbo Mode enables large-scale simulations to empirically verify the advantages of switching strategies.

Project Objective

The primary goal of this project is to provide an intuitive and visually refined platform that allows users to:

Experience the Monty Hall dilemma interactively by selecting doors and making real-time decisions.

Visualize outcomes clearly using high-quality graphical assets (SVG or image-based), avoiding emojis or novelty visuals.

Validate probability theory empirically through rapid simulations that demonstrate the statistical advantage of switching.

Analyze counterfactual outcomes by showing what would have happened had the opposite decision been made.

Game Rules (Cash Edition)

Setup

There are three doors.

One door conceals a Cash Prize.

The remaining two doors conceal Nothing (represented by a neutral “Bust” or empty asset).

Initial Selection

The user selects one door.

Host Reveal

The host opens one of the unselected doors that does not contain the cash.

Decision Point

The user chooses whether to STICK with the original selection or SWITCH to the remaining unopened door.

Outcome

All doors are revealed.

If the chosen door contains the cash, the user wins.

Core Features
Interactive Game Show Mode

A visually engaging, step-by-step experience that mirrors a real game show.

Flow

User selects a door (highlighted visually).

A brief pause introduces tension.

The host reveals a losing door.

Two decision buttons appear: STICK or SWITCH.

Final doors open and the result is displayed.

A post-game explanation shows the counterfactual outcome:

“You stuck with Door 1 and lost. If you had switched to Door 2, you would have won.”

Turbo Simulation Mode (Statistical Bay)

A dedicated analytics dashboard for high-volume simulations.

Pre-Simulation

Displays expected theoretical outcomes:

Stay Win Rate ≈ 33%

Switch Win Rate ≈ 66%

Simulation

User selects a simulation size (e.g., 1,000 games).

The system runs simulations instantly.

Post-Simulation (Live Statistics)

A dynamic dashboard displays:

Always Stay win rate (yellow progress bar).

Always Switch win rate (blue/purple gradient bar).

Exact win/loss counts.

A note reinforcing convergence toward theoretical values as simulations increase.

Visual Design & Interface
Design Philosophy

Theme: Dark mode with a high-stakes game-show atmosphere.

Color Palette: Deep greens, gold accents, and neutral dark tones.

Visual Assets:

cash_stack.svg — winning outcome

empty_vault.svg — losing outcome
(No emojis are used anywhere in the interface.)

Layout Overview
+-------------------------------------------------------+
|  MONTY HALL: CASH VISUALIZER                          |
+-------------------------------------------------------+
|                                                       |
|   [ DOOR 1 ]       [ DOOR 2 ]       [ DOOR 3 ]        |
|                                                       |
|   Status: Host revealed Door 3 is empty               |
|                                                       |
|   [ STICK (Door 1) ]   [ SWITCH (Door 2) ]            |
|                                                       |
+-------------------------------------------------------+
|  IMPACT ANALYSIS                                      |
|  "You stuck and lost. Switching would have won."     |
+-------------------------------------------------------+
|  STATISTICAL BAY (TURBO MODE)                         |
|  [ Run 1000 Games ]                                   |
|                                                       |
|  Live Statistics                                      |
|                                                       |
|  Always Stay                                          |
|  [██████________] 30.2%                               |
|  302W / 698L (1000 games)                             |
|                                                       |
|  Always Switch                                       |
|  [██████████____] 69.8%                               |
|  698W / 302L (1000 games)                             |
|                                                       |
|  Expected: Stay ≈ 33% | Switch ≈ 67%                  |
+-------------------------------------------------------+

Technical Design
Counterfactual (“What If”) Engine

Each simulation evaluates both strategies simultaneously using the same game state. This ensures a fair, unbiased comparison between sticking and switching.

// Pseudo-code for simulation logic
games.forEach(game => {
  // Randomly place prize
  // Player selects a door
  // Host reveals a non-prize door

  // Evaluate STAY strategy
  if (playerPick === prizeDoor) stayWins++;

  // Evaluate SWITCH strategy
  if (playerPick !== prizeDoor) switchWins++;
});


This approach guarantees that statistical differences arise solely from strategy choice, not random variance.

Getting Started

Clone the repository.

Install dependencies:

npm install


Add required asset images to /public/assets.

Start the development server:

npm start


Use Turbo Mode to run simulations and observe statistical convergence in real time.

License & Usage

This project is intended for educational, demonstrative, and analytical purposes. Contributions and enhancements are welcome.

