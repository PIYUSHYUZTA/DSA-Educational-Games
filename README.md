# DSA Educational Games

> Practice stacks, sorting and pathfinding by playing small games in your browser.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)

This is a small arcade that turns data structures and algorithms (DSA) into games. You race a bubble sort, try to beat a breadth-first search to the end of a grid, and watch a stack grow and shrink one block at a time.

## Key features

| Game | Your goal | Idea behind it |
| --- | --- | --- |
| **Sorting Race** | Drag bars into order before the computer finishes (5 levels) | Bubble sort |
| **Path Finder** | Reach the end of the grid before the computer does (5 levels) | Breadth-first search |
| **Maze Runner** | Reach the green exit before the timer runs out (5 levels) | Mazes built with depth-first search |
| **Stack Attack** | Let falling blocks build a stack to its target height, and pop the top one when you like (5 levels) | Stacks: last in, first out |
| **Memory Master** | Match more pairs than the computer (3 levels) | Memory and matching |
| **Tower Defense** | Place towers to stop waves of enemies | In progress: the match currently ends right after it starts |

The site also has a 3D game menu, sound effects and local player accounts. The `c_backend` folder holds small C programs built on the same ideas, such as a bracket checker, a bank queue, a task scheduler with a priority queue, and a text editor with undo and redo.

## Screenshot

![The arcade menu with six games: Tower Defense, Maze Runner, Memory Master, Sorting Race, Path Finder and Stack Attack](docs/screenshot.jpg)

## Quick start

**You need:** [Node.js](https://nodejs.org) 18 or newer, [Git](https://git-scm.com) and an internet connection, because the page loads React and GSAP from the web.

**On Windows,** run these commands in Command Prompt. PowerShell blocks `npm` by default.

1. Get the code and install it:

   ```bash
   git clone https://github.com/PIYUSHYUZTA/-DSA-Educational-game.git dsa-games
   cd dsa-games
   npm install
   ```

2. Start the server. Press Ctrl+C when you want to stop it.

   ```bash
   npm start
   ```

3. Open <http://localhost:3000> in your browser.

## How to use it

1. Click **New player? Register**, make up a username and password, and click **Create Account**.
2. Click **Already have account? Login**, sign in and click **Enter Game**.
3. Pick a game from the menu and press its start button.

| Game | Controls |
| --- | --- |
| Sorting Race | Drag the bars with the mouse |
| Path Finder | Click the next square along your path |
| Maze Runner | Arrow keys or WASD |
| Stack Attack | Space pops the top block and costs 5 points |
| Memory Master | Click two cards to flip them |

**Play on your own computer only.** This is a learning project, and it isn't safe to put on the internet. Passwords are saved as plain text in `data/users.json`, so don't use a real one.

## Tech stack

- **Games:** JavaScript, HTML Canvas, React 18, GSAP
- **Server:** Node.js, Express
- **Console programs:** C

## What's next

- Fix the wave timing in Tower Defense
- Save scores between visits
- Store passwords safely

## Contributing

Bug reports, ideas and pull requests are welcome. Start with an [issue](https://github.com/PIYUSHYUZTA/-DSA-Educational-game/issues), or read [how to contribute](https://github.com/PIYUSHYUZTA/.github/blob/main/CONTRIBUTING.md).

## License

[MIT](LICENSE). You can use, change and share the code, as long as you keep the license text with it.

## Author

Piyush Nawani · [GitHub](https://github.com/PIYUSHYUZTA) · [LinkedIn](https://www.linkedin.com/in/piyush-nawani-b60030249)
