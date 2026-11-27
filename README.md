<div align="center">

# 🚀 Mission ARES

**A Mars outpost strategy game for kids 7–12. Every choice costs something, and the solar storms, the weather and the radio delay come from real NASA data.**

[![Play now](https://img.shields.io/badge/▶_Play_now-nasa--game--pi.vercel.app-e8743b?style=for-the-badge)](https://nasa-game-pi.vercel.app)

[![NASA Space Apps 2026](https://img.shields.io/badge/NASA_Space_Apps-2026_Cairo-0b3d91?style=flat-square)](https://www.spaceappschallenge.org/)
![React 19](https://img.shields.io/badge/React-19-61dafb?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646cff?style=flat-square&logo=vite&logoColor=white)
![Deployed on Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000?style=flat-square&logo=vercel)

<img src="docs/screenshots/hub.png" alt="The base on Mars: four rooms, the crew tablet and two jobs to choose from" width="820" />

</div>

---

## ⚡ Try it in 30 seconds

1. Open **[nasa-game-pi.vercel.app](https://nasa-game-pi.vercel.app)**. It runs in any browser: no install, no account. On a phone, hold it sideways.
2. Press **▶ Start mission** for the full 10-minute story, or **For judges** for a 3-minute guided tour that jumps straight to each scene.
3. Want the same demo every time? Use **[nasa-game-pi.vercel.app/?judge=1](https://nasa-game-pi.vercel.app/?judge=1)**.

## ✨ Highlights

- **Live NASA data in the gameplay**: the solar storm is a real coronal mass ejection pulled from NASA's DONKI API, with real Mars radiation readings from Curiosity, real Jezero temperatures from Perseverance and today's real Earth–Mars message delay.
- **Real trade-offs, not trivia**: Power, Water and Air are shared by everything, so each choice helps one system and costs another.
- **Checked by simulation**: a balance script plays **1.86 million games** across 540 situations to prove every choice has a cost and the top badge is always reachable.
- **Zero image or audio assets**: every drawing is SVG made in code and every sound is synthesized with the Web Audio API (apart from two NASA photos).
- **Never breaks**: every data source has a saved fallback and a hard timeout, so the game plays the same offline, on a slow network or when the API is rate-limited.
- **Accessible**: keyboard play, reduced-motion support, adjustable text speed, meters that never rely on color alone, landscape phone layout.

## 🎯 The problem

Space content for kids is usually posters and facts: it shows *what* astronauts do, never *why*. The hard part of a Mars mission is the decisions: power is shared by the air machine, the greenhouse and the rover; water is for drinking, plants **and** radiation walls; a message to Earth takes up to 24 minutes. Kids almost never get to make those decisions themselves.

Built for the **NASA Space Apps Challenge 2026 (Cairo)**. The challenge: design a game that lets students run a lunar or Martian outpost and feel the trade-offs between life support, radiation shielding, power and food.

## 🎮 How it plays

A boy stows away on a crew of four flying to Jezero Crater. On Mars the Commander hands him the crew tablet: **Power, Water, Air** and the **crew's faces**. Then:

1. **Two jobs, one crew.** Greenhouse or rover first? The job that waits gets harder, and both prices show before you pick.
2. **The job.** *Greenhouse:* drag water drops and set the lamp; the plants react live. *Rover:* pick a heater for the real Jezero temperature, wait for Earth's advice or go now, and find the rock the science team needs.
3. **The night.** Five people breathe and Air goes down. Connect the oxygen maker's pipes (it turns Power and Water into Air).
4. **The solar storm.** A real eruption on the Sun. Mission Control sends a forecast; you pick a thin, medium or thick water shield. Forecasts can be wrong.
5. **The second job**, with what is left. Then a badge, a recap of every choice and "Back on Earth" cards linking the mission to real life.

There is no game over: if a meter would hit zero, an emergency backup saves the crew and costs 3 points.

<table>
  <tr>
    <td><img src="docs/screenshots/storm.png" alt="The storm forecast from a live NASA DONKI event" /></td>
    <td><img src="docs/screenshots/storm-result.png" alt="The radiation card with real NASA RadLab readings from Mars" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Storm forecast built from a live NASA DONKI event</sub></td>
    <td align="center"><sub>Real Curiosity radiation readings during a 2024 storm</sub></td>
  </tr>
</table>

## ⚖️ The trade-offs

| Topic | In the game | No free choice |
|---|---|---|
| Life support | The oxygen maker turns 1 Power + 1 Water into 2 Air every night; rover trips use Air | Every rock and every night costs Air |
| Radiation shielding | Thin / medium / thick shield of water tanks | Thicker = more Power now and less water for plants; too thin = crew −2 per size |
| Power budgeting | Lamp, heater, rover, oxygen maker and shield all use Power; a little returns at sunrise | Power spent today is not there tomorrow |
| Food production | Water and light for a real space crop | Too little wilts (crew −1); more grows a lush harvest but empties the tanks |
| Communication delay | Ask Earth for a shortcut (today's real delay), or go now | Waiting makes trips cheaper, but the dust storm allows one rock fewer |

## 🛰️ Real NASA data

| Data | Source | What it changes | Live or saved |
|---|---|---|---|
| Solar eruptions (CMEs) reaching Mars | **NASA DONKI** API with **WSA-Enlil** model runs | Storm speed sets the forecast; DONKI event ID shown on screen and linked | **Live** (last 30 days), with 3 saved real Mars-bound events as fallback |
| Radiation on Mars | **NASA RadLab / OSDR**: Curiosity RAD, Gale Crater | Chart of real hourly readings, 19–22 May 2024 (4 → 304 µGy/h) | Saved |
| Jezero temperatures | **Perseverance MEDA** weather station | How cold it is; the heater must match | Saved (5 real readings) |
| Earth–Mars distance | **NASA/JPL** planet positions | Today's one-way message delay (≈4–24 min) | Calculated live |
| Jezero from orbit | **NASA/JPL-Caltech/MSSS**, MRO, PIA23239 | Real photo on the rover map | Saved image |
| Sun eruption photo | NASA/JPL Photojournal PIA21836 | Shown beside the forecast | Saved image |
| Space biology | **NASA OSDR** study OSD-268 (ISS Veggie lettuce) | Why fresh food matters to the crew | Saved |
| Space crops | NASA Veggie & Plant Habitat experiments | A different real crop each game | Facts |
| Food in remote places | **Canadian Space Agency** (Naurvik greenhouse) | A "Back on Earth" card | Fact |

Game-design numbers (meter costs, points, badge limits, crop needs) are labeled as made up. Every source is listed in the in-game **NASA data** screen and in [`src/game/sources.ts`](src/game/sources.ts).

## 📊 Does it work?

- **Balance, proven by simulation.** `npm run balance` plays every possible game: 540 situations (crop × order × cold × forecast × hit type × target rock), **1.86 million** finished games.
  - Scores run 17–39. The best plan scores 31+ in every situation, so **Gold is always reachable**; about 10% of random play gets it and about half reaches Silver.
  - No choice is free: the best plan always matches the heater to the cold, waits for Earth in about half the situations and sometimes shields thicker than forecast.
- **Unit tests.** `npm test` covers meters and backups, the night, greenhouse, garage, rover, storm, forecast odds, the Earth–Mars delay, score and badges.
- **Build and lint.** `npm run build` (strict TypeScript) and `npm run lint` pass.

## 🛠️ Tech stack

| Layer | Choice |
|---|---|
| UI | React 19 + TypeScript (strict) |
| Build | Vite 8 |
| Graphics | Hand-written SVG components, CSS animation |
| Audio | Web Audio API (synthesized, no audio files) |
| Data | NASA DONKI REST API (live), bundled NASA datasets (fallback) |
| Quality | `node:test` unit tests, Monte-Carlo balance script, oxlint |
| Hosting | Vercel |

<details>
<summary><b>Project structure</b></summary>

```
src/
├── prologue/    # opening story
├── cruise/      # flight to Mars
├── touchdown/   # landing and the crew tablet
├── hub/         # the base, the night and the oxygen puzzle
├── greenhouse/  # crop rules and the greenhouse job
├── rover/       # garage, weather, Earth–Mars delay, rover map
├── storm/       # NASA DONKI client, RadLab data, shield choice
├── result/      # score, badges, recap, "Back on Earth"
├── game/        # shared state, timeline, audio, sources, judge mode
└── sim/         # balance simulation
tests/           # rule tests
```
</details>

## 💻 Run it locally

```bash
npm install
npm run dev        # http://localhost:5173
npm test           # rule tests
npm run balance    # balance simulation
npm run build      # production build in dist/
```

**NASA API key (optional):** copy `.env.example` to `.env` and add your free key from [api.nasa.gov](https://api.nasa.gov). On Vercel, set `VITE_NASA_API_KEY` in the project's environment variables. Without a key the game uses NASA's shared `DEMO_KEY`, which is often rate-limited, so you will mostly see the saved storms.

## 📚 More

- [Teacher guide](TEACHER_GUIDE.md): discussion questions for each scene, for a class or a family.
- [Developer notes and changelog](CHANGELOG.md): how each scene is built, phase by phase.

## 👥 Team

- [Fares Moustafa](https://github.com/faresmoustafa1)
- [Eman Ahmed](https://github.com/eman383)
- [Merna Hossam](https://github.com/mernahossamsabra-spec)

## 🤖 AI use

We used Claude, an AI assistant by Anthropic, to help write and review code and text, and to review the project against the judging criteria. Every NASA fact and number is listed with its source in the game's **NASA data** screen and in [`src/game/sources.ts`](src/game/sources.ts), so it can be checked.
