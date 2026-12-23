# iDrive 7 apps

Free apps for BMW iDrive 7 head units (MGU), installed through the community MGU Store. A fork of [jsbaughman/apps](https://github.com/jsbaughman/apps), itself a fork of [bimmer-lab/apps](https://github.com/bimmer-lab/apps), that keeps the free Cluster Themes, with all eleven themes of version 0.36.

| App | Version | What it does |
| --- | --- | --- |
| [Cluster Themes](apps/cluster_themes/README.md) | 0.38.0 | Redraws the instrument cluster in one of eleven themes |
| [HUD Widgets](apps/idrive_hud_widgets/README.md) | 0.17.9 | Your own readouts on the windshield HUD |
| [Weather](apps/weather/README.md) | 0.1.0 | Weather on the center screen, with a home-screen widget |

## Install

1. Install **cluster-render** first, from the `robertnisipeanu/idrive-apps` Store source. Cluster Themes and HUD Widgets draw through it.
2. In the Store, go to **Settings, Add source**, enter **`sparner-iq/jsb-apps`**, and install the apps you want. Keep only one source that offers Cluster Themes: `bimmer-lab/apps` uses the same app id.
3. Open the app from the apps menu on the center screen to pick a theme or layout.
4. The head unit's clock runs on UTC, so set **Settings, Time zone (clock)** once.

## Cluster Themes

### Apex

A needle dash in a mid-engine supercar style: boost and oil temperature bars on the left, tyre pressures on the right, all on carbon with a muted red glow.

<p align="center"><img src="docs/images/cluster-apex.png" width="900" alt="Apex"></p>

### Veloce

An Italian supercar style: a wide arc of lit rev tiles round a big red gear, on a dark hex-cell backdrop.

<p align="center"><img src="docs/images/cluster-veloce.png" width="900" alt="Veloce"></p>

### Circuit

A German track-car style: three round dials with red number bands on carbon, white type and blue tyre temperatures.

<p align="center"><img src="docs/images/cluster-circuit.png" width="900" alt="Circuit"></p>

### Aero

A British hypercar style: a silver rev rail across the top of deep navy, with orange accents and a big gear in the middle.

<p align="center"><img src="docs/images/cluster-aero.png" width="900" alt="Aero"></p>

### Vetro

An Italian GT style: a round dial under glass on a perforated metal floor, framed by blue glass panels.

<p align="center"><img src="docs/images/cluster-vetro.png" width="900" alt="Vetro"></p>

### Hexa

A wide glass rev arc over a floor of raised hex tiles lit cyan, with readouts in angled glass panels on both sides.

<p align="center"><img src="docs/images/cluster-hexa.png" width="900" alt="Hexa"></p>

### Giallo

A hooded rev counter with a yellow face, lit through like the classic yellow dials, between two round pods.

<p align="center"><img src="docs/images/cluster-giallo.png" width="900" alt="Giallo"></p>

### Rosso

A round rev counter with the gear in its middle, between two lens-shaped panels on red carbon.

<p align="center"><img src="docs/images/cluster-rosso.png" width="900" alt="Rosso"></p>

### Viaggio

A touring layout: Waze's map across the whole cluster, with a small rev counter at the left and the speed up top.

<p align="center"><img src="docs/images/cluster-viaggio.png" width="900" alt="Viaggio"></p>

### Notte

A chrome-ringed rev counter between a map or readout panel and a now playing panel, on deep navy with blue edge light.

<p align="center"><img src="docs/images/cluster-notte.png" width="900" alt="Notte"></p>

### Pista

A race-car style rev band with shift lights over a big speed, oil, coolant and boost bars on the left, and the tyre pressures on the right (or Waze's map in Comfort).

<p align="center"><img src="docs/images/cluster-pista.png" width="900" alt="Pista"></p>

## HUD Widgets

<img src="apps/idrive_hud_widgets/icon.png" width="72" align="left" alt="HUD Widgets icon">

Puts your own readouts on the windshield HUD: gear, shift lights, boost, oil, coolant and intake temperatures, a G-meter and trip figures. Ten layouts, in Classic, M and Night colours (Cruise and Retro bring their own). [Read more](apps/idrive_hud_widgets/README.md)

## Adding an app

Each folder in `apps/` is one app: `apps/<id>/app.json` and `main.js`. The Store finds it by itself through `mgu-repo.json`, so there is no list to update. See [docs/DEVELOPING.md](docs/DEVELOPING.md).

- Run it on a computer first: `node bench/server.js <id>`, then open http://localhost:8078.
- `shared/` holds code used by more than one app. List every file an app needs under `"shared"` in its `app.json`.
- Raise `"version"` in `app.json` with every change, so the Store offers the update.
- Don't use GitHub's **Sync fork**: upstream removed Cluster Themes and changed `shared/` since, so a sync can break or remove it.

## Use at your own risk

These are unofficial apps made by hobbyists. They are not made, approved or supported by BMW, and the people who wrote them are not responsible for anything that happens to your car or to you while using them.

- Installing apps that don't come from BMW on your head unit is done at your own risk and may affect your warranty.
- The apps only read data from the car. They never write to or change any control unit.
- A cluster theme or HUD layout draws over BMW's own displays. Readouts are for information only: don't rely on them for safety, and always follow BMW's own warnings. If anything looks wrong, pick Off and BMW's display comes back.
- Don't set up or change the apps while driving. Keep your eyes on the road.
- The apps are provided as is, without any warranty, under the MIT licence. You use them entirely at your own risk.

## Credits

- [cauliflowermossgrape/idrive7-apps](https://github.com/cauliflowermossgrape/idrive7-apps): the MGU App Kit (MIT) these apps are built on, and the Redline app the shift scoring comes from (Redline's HUD by [@biscotit](https://github.com/biscotit)).
- [robertnisipeanu/idrive-apps](https://github.com/robertnisipeanu/idrive-apps): cluster-render, which draws on the HUD and the cluster.
- Barlow, Michroma and Orbitron typefaces (SIL Open Font License).
- [jsbaughman/apps](https://github.com/jsbaughman/apps) and [bimmer-lab/apps](https://github.com/bimmer-lab/apps): the apps themselves. jsbaughman now sells Cluster Themes Pro, with more themes, at [cluster-works.com](https://cluster-works.com).

## Licence

MIT. Third-party parts are listed in each app's `NOTICE`. To work on the apps, see [docs/DEVELOPING.md](docs/DEVELOPING.md).
