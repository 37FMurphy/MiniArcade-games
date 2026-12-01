# MiniArcade

**Seven classic arcade games, rebuilt from scratch in vanilla JavaScript and wrapped in a dark neon arcade hub. No frameworks, no build step, no dependencies.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

**▶ Play it live: [37fmurphy.github.io/MiniArcade-games](https://37fmurphy.github.io/MiniArcade-games/)**

## The games

| Game | Highlights |
| --- | --- |
| **Snake** | Neon trail, golden apples, level system |
| **2048** | Animated tile merges, undo, win and lose screens |
| **Tetris** | Ghost piece, next-piece preview, hard drop |
| **Breakout** | Mouse, keyboard or touch control, multi-hit bricks |
| **Minesweeper** | Three difficulties, chord reveal, timer and best times |
| **Memory Match** | Three grid sizes, flip animations, move and time tracking |
| **Flappy Bird** | Starfield sky, animated bird, speed ramps with score |

## Features

- **Arcade hub** – filter games by Classic, Puzzle, Action or Strategy.
- **Mobile ready** – responsive layout with swipe and touch controls in every game.
- **High scores** – best scores are saved in the browser with `localStorage`.
- **Shared design system** – one stylesheet with CSS custom properties powers every page.

## Run locally

No install needed. Clone the repo and open `index.html`, or serve the folder:

```bash
git clone https://github.com/37FMurphy/MiniArcade-games.git
cd MiniArcade-games
python3 -m http.server 8080     # http://localhost:8080
```

## Project structure

```
index.html     arcade hub
games/         one self-contained HTML file per game
css/style.css  shared theme and layout
```

## Author

Built by **Finn Murphy** · [GitHub](https://github.com/37FMurphy)
