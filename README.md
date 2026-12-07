# 3-State Life Simulator

An interactive, infinite-grid cellular automaton simulator inspired by **Conway's Game of Life**—expanded with a third cell state, hexagonal grids, and fully editable transition rules. Built just for fun!

🔗 **Live Demo:** [3statelife.github.io](https://github.io)

---

##  Screenshots

### Square Grid Mode (8 Neighbors)
![Square Grid Mode](square-grid.png)
*A 15×15 random noise patch on the classic square grid, showing all three cell states (`0` Off in black, `1 (a)` in slate grey, and `2 (b)` in white) alongside the sidebar controls and custom rule editor.*

### Hexagonal Grid Mode (6 Neighbors)
![Hexagonal Grid Mode](hex-grid.png)
*The simulator switched to Hexagonal mode, where each cell interacts with 6 surrounding honeycomb neighbors for completely different geometric patterns and wave behaviors.*

---

##  Features

* **3 Cell States:** Instead of just "alive" or "dead," cells exist in three states: `0` (Off), `1` (State `a`), and `2` (State `b`).
* **Square & Hexagonal Grids:** Switch seamlessly between a classic **Square grid** (8 neighbors) and a **Hexagonal grid** (6 neighbors).
* **Infinite Canvas:** Smoothly pan and zoom across an endless grid to watch massive patterns evolve.
* **Custom Rule Editor & Mutation:** Define exact neighbor conditions (`# of a` and `# of b`) for every state transition, or hit **Mutate** to discover unexpected behaviors automatically.
* **12+ Built-in Presets:** Experiment with curated ecosystems right out of the box, including *Conway's Game of Life*, *Brian's Brain*, *Spiral Waves*, *Predator & Prey*, *Symbiotic Coral*, and *Snowflake Crystal*.
* **Noise Generator:** Quickly populate the center of the grid with random noise patches ranging from `3×3` to `25×25`.
* **Custom Colors:** Customize individual state colors or toggle between built-in palettes (*Black/Grey/White* and *Black/White/Red*).
* **Shareable Grids & Rules:** Copy and paste your exact grid state and custom rule set as text to save or share your discoveries.

---

##  Controls & Shortcuts

### Mouse Controls
* **Left-click / Drag:** Paint active cells onto the grid
* **Right-click / Shift + Drag:** Pan around the infinite grid
* **Scroll Wheel:** Zoom in and out

### Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `Space` | Play / Pause simulation |
| `S` or `→` | Advance forward one generation (Step) |
| `Z` or `←` | Undo last action |
| `C` | Clear the grid |
| `N` | Generate a random noise patch |
| `M` | Mutate the current transition rules |

---

##  How the Rules Work

Every cell checks its surrounding neighbors (`8` on a square grid, `6` on a hexagonal grid) to decide what state it will become in the next generation:

1. Each transition (e.g., `0 → 1`) has a list of conditions defined by two numbers: required **`a` neighbors** and required **`b` neighbors**.
2. For example, adding `1` and `2` to the `0 → 1` rule means an empty cell (`0`) will turn into state `1 (a)` if it touches **1 `a` cell** and **2 `b` cells**.
3. Add multiple conditions to make a transition happen more easily, or remove all conditions to block that transition completely.

---

##  Built With

* **HTML5**
* **CSS3**
* **Vanilla JavaScript** *(using `<script>`—zero frameworks, libraries, or build steps required!)*

##  Running Locally

No installation or setup is needed. If you want to run a copy on your own computer:

1. Download or clone this repository.
2. Double-click `index.html` to open it in any web browser.

---

##  License

This project is open source and available under the [MIT License](LICENSE).
