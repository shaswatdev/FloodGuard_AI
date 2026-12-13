# FloodGuard AI 🌧️

**Predict. Prevent. Protect.** A browser strategy game about protecting a small city from monsoon floods.

Game for Good 2026 · PS01 Rebuild India: Intelligent Cities

**▶ Play:** _add your GitHub Pages link here_  
**🎬 Demo video:** _add your video link here_

## How to play
1. Tap a tile. Red tiles flood first, green tiles are safer.
2. Spend money on drains, barriers, alerts, boats and helicopters.
3. Press **Start Storm** and save as many people as you can.
4. Survive 5 storms, each stronger than the last.

## Features
- 3D city view with rotate and zoom, plus a street-level view
- AI Flood Advisor that ranks risky tiles and can apply a plan
- **Storm Digital Twin**: shows each house's chance of flooding and updates as you build
- Sound effects for storms, buttons and results, with a mute button

## Intel AI PC technology
| Technology | What it does in the game | Fallback |
|---|---|---|
| **WebNN** (NPU / GPU / CPU) | Runs a small neural network that forecasts flood risk | JavaScript on CPU |
| **WebGPU** (integrated graphics) | Simulates 16,384 storms for the Digital Twin | 2,048 storms on CPU |

The neural network (4→16→16→1) is trained in your browser at startup on synthetic data generated from the game's flood formula. It is not trained on real flood records. All AI and simulation run on your device.

The game shows which processor is actually in use. WebNN needs a browser with WebNN support enabled (recent Chrome or Edge). Open **Intel AI** in the game to see the details and run a benchmark.

## Run it locally
Download `index.html` and open it in Chrome or Edge. No installation or build step.

## Tech
HTML, CSS and JavaScript in one file. Canvas 2D, Web Audio, WebNN, WebGPU. No external libraries.
