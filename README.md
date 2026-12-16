# Tenerife sunset log · 特内里费晚霞预报存档

Every morning (Canary time, after about 09:20) a script on my Mac records the sunset / sunrise colour forecast for six regions of Tenerife for the coming days, then checks a public webcam and records what the sky actually did at yesterday's sunset and this morning's sunrise. Git commit times prove each forecast was written in advance.

每天早上（约 09:20 以后）用公开摄像头看昨天日落、今天日出的实际天空，存下结果；再存当天及未来 7 天的晚霞 / 朝霞预报。git 提交时间可以证明预报是事先写的。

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

Compare with `forecasts/<same date>.json` → `sunset.north.<date>`. One camera only, a few frames an evening, and the thresholds are copied from the [London log](https://github.com/Jialunx/london-sunset-log) — not yet calibrated for Tenerife (`rule: tf-v0`).

## sunrise/outcomes/YYYY-MM-DD.json

Same camera, frames between 06:45 and 09:15 local, from 2026-12-16. The camera faces west, so it shows clouds overhead and to the west lit by the rising sun, not the sun itself. The reference is the **last** frame (full daylight), because the early frames are still dark. Compare with the previous day's `forecasts/<date − 1>.json` → `sunrise.north.<date>` (issued the morning before, so about 22 hours ahead).

日出：同一个摄像头，2026-12-16 起记录当地 06:45–09:15 的画面。摄像头朝西，看不到太阳，看的是头顶和西边的云有没有被照红。参照用最后一张（天已大亮）。对照前一天发布的预报。

Data: Open-Meteo (CC BY 4.0), Windy webcams.
