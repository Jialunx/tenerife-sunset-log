# Tenerife sunset log · 特内里费晚霞预报存档

Every morning (Canary time) a script on my Mac records the sunset / sunrise colour forecast for six regions of Tenerife **before** the evening happens, then the next morning checks a public webcam and records what the sky actually did. Git commit times prove each forecast was written in advance.

每天早上先存当天及未来 7 天的晚霞 / 朝霞预报，第二天早上再用公开摄像头看实际天空，存下结果。git 提交时间可以证明预报是事先写的。

## forecasts/YYYY-MM-DD.json

Issued that morning. `sunset[region][date]` and `sunrise[region][date]`:

- `p` — 0–1 chance of colour at the best moment (sunset −10…+20 min, sunrise −20…+10 min)
- `models_yes` — how many of the 5 weather models (ECMWF, ICON, GFS, Météo-France, UK Met Office via Open-Meteo) say yes (≥ 0.35)
- `per_model`, `short` (one-line summary in Chinese), `time` (sunset / sunrise in UTC)

Regions: `sw` south-west coast, `west` Teno, `high` Teide plateau (above the cloud sea), `north` north coast, `ne` Anaga, `se` south-east coast.

## outcomes/YYYY-MM-DD.json

What the sky did, measured from the Windy webcam at La Quinta, Santa Úrsula (north coast, facing west). Numbers only, no images.

- `warm` — share of the sky that turned red / orange / pink, minus the share in the earliest (still bright) frame
- `label` — `burn` (≥ 0.21), `meh` (≥ 0.10), `grey`, or `null` (no usable frames)

Compare with `forecasts/<same date>.json` → `sunset.north.<date>`. One camera only, a few frames an evening, and the thresholds are copied from the [London log](https://github.com/Jialunx/london-sunset-log) — not yet calibrated for Tenerife (`rule: tf-v0`). Sunrise is forecast but not checked yet (no east-facing camera).

Data: Open-Meteo (CC BY 4.0), Windy webcams.
