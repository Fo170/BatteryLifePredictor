# BatteryLifePredictor — Usure, SOH et fin de vie

[![License: GPL-3.0](https://img.shields.io/badge/License-GPL%20v3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Version](https://img.shields.io/badge/Version-1.6.1-brightgreen.svg)](https://github.com/Fo170/BatteryLifePredictor/releases)

Bibliothèque **header-only C++11** qui prédit la **durée de vie résiduelle** d'une batterie
en combinant **usure calendaire** (Arrhenius, SEI lithium, PSoC/corrosion plomb) et **usure
cyclique** (règle de Miner + comptage rainflow), plus un **Kalman 1D** sur la dérive de
capacité. Produit **SOH**, **EFC**, **EOL** (jours restants, années).

> **Auteur** : FOURNET Olivier · org `Fo170` · **GPL-3.0-only**.

## Dépendances

- [`BatteryModels`](https://github.com/Fo170/BatteryModels) (modèle + `techSeiRate`/`psoc`/`corrosion`).
- [`BatteryKalman`](https://github.com/Fo170/BatteryKalman) (SoC et capacité).

## Utilisation rapide

```cpp
#include <BatteryModels.h>
#include <BatteryKalman.h>
#include <BatteryLifePredictor.h>

BatteryLifePredictor life;
life.begin(&model, &kalman, capacityNew, initialWearPct);   // usure initiale en %
// boucle :
life.update(V, I, T, dt_hours);                            // dt en HEURES (≤ 1 h)
float soh  = life.getSOH();
float days = life.getDaysToEOL();
```

## Modèles combinés

| Modèle | Rôle |
|---|---|
| **Miner** (dommage linéaire) | `usure += 1/N(dod)` ; EFC = Σ(dod/100) |
| **Rainflow** (streaming 3 points) | comptage des cycles d'amplitude |
| **Arrhenius** | `N(dod,T) = N0·e^(−k·dod) · e^(Ea/R·(1/T−1/T_ref))` |
| **van't Hoff / sulfatation** (plomb) | décroît N à chaud (`powf(0.5, ΔT/vh)`) |
| **SEI** (lithium) / **PSoC + corrosion** (plomb) | accélération **calendaire** par technologie (v1.6.0) |
| **Régression linéaire** | dérive de capacité sur l'historique |
| **Kalman 1D** | lissage de la dérive `[a,b]` |

## API principale

| Méthode | Rôle |
|---|---|
| `begin(model, kalman, capacityNew, initialWearPct)` | init |
| `update(V, I, T, dt_hours)` | un pas (dt ≤ 1 h, sinon ignoré) |
| `getSOH()` / `getEFC()` / `getMinerDamage()` | santé / cycles équivalents / dommage |
| `getRemainingLifeYears()` / `getDaysToEOL()` | durée de vie résiduelle |
| `getNominalCyclesAtDOD(dod, T)` | cycles à un DOD/température |
| `setWearInit(...)` / `setWearCycle(...)` | recalage de l'usure |
| `getState()` / `setState(...)` | persistance (magic + version) |

## Historique

CHANGELOG complet dans [`CHANGELOG.md`](CHANGELOG.md).

## Licence

**GPL-3.0-only** — voir [`LICENSE`](LICENSE).
