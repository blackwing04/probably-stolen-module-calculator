# Probably Stolen Toolbox（深空當鋪 工具箱）

A fan-made toolbox for **Probably Stolen**: a module bay layout calculator that finds the best way to arrange the modules you actually own, plus an item database.

**Use it here:** https://blackwing04.github.io/probably-stolen-module-calculator/

Languages: English · 繁體中文 · 简体中文 (switch at the top right).

## Features

- **Item database** – every item in game version 1.0.1.5 with base value, inventory size, category and contraband level. Search, filter by category, and open an item for its in-game description, which clients buy it, and similar items.

- **Best layout** – enter your modules (type, shape, effects; stats are calculated automatically) and pick a goal:
  - *Quality first* – reach a minimum Quality, then optimise a secondary stat
  - *Speed first* – enter the machine's base speed and the speed you need per day
  - *Power saving* – lowest power use while keeping a minimum speed or Quality
- Handles Top Mount, Side Mount, Receiver, Negative Feedback, Premium / Inferior, Overcharged, Degrading, Learning Algorithm and Support Nodes, using the game's rounding (shape multiplier first, then each effect in tooltip order, truncating at every step).
- **Import from save** – reads `save_<n>.es3` from
  `%USERPROFILE%\AppData\LocalLow\Questing Goose Studio\Probably Stolen\`.
  Only storage modules are used by default; modules inside machines are added only if you tick that machine. Results show where each module currently is (machine, storage tab).
- **Apply** – after installing a layout in game, press *Apply* so the page keeps track of what moved back to storage.
- **New module check** – see which machine a new module would improve most, filtered by what each machine's stats actually do.

## Privacy

Everything runs in your browser. Save files are read locally and are never uploaded or modified.

## Sources

Stat formulas and per-machine stat effects come from community guides (wikily.gg, allthings.how, treyexgaming.com, gamewith.ai) and were checked against in-game tooltips and save data. Some English names for hydroponic modules and some Simplified Chinese effect names are unverified translations.

Not affiliated with Questing Goose Studio or tinyBuild.

物品明細頁的「哪裡拿」涵蓋：客人帶來、拾荒、補給箱與容器內容、3D 打印、機器產出、拆解加工、地下交易所、配給站、人脈附贈、劇情獎勵與開局物品（613 件中 593 件有取得方式）。
