# Tweakers — reactie @storeman (dc_eff + RTE-kalibratie)

Plakbaar:

---

@storeman Kort update over mijn Zendure 3× SolarFlow 2400 AC+ in DAO.

**Probleem:** bij een spreiding van ca. 30 → 40 ct/kWh bleef de accu op 0 W. Ik had stages ~0,88–0,93 én `dc_to_bat`/`bat_to_dc` op **0,94**. DAO vermenigvuldigt die lagen (stages = AC↔DC, dc_* = pack). Model-RTE werd daardoor ~**73%** @7,2 kW, terwijl mijn gemeten lifetime RTE (`export/import`) **~83,7%** is. Break-even vanaf €0,30 zat daardoor rond €0,41 — dus 40 ct “zag” DAO als verlies.

Volgens DOCS horen stages alleen de omvormer te zijn; `dc_*` is apart. Bij een AC-coupled Zendure zit het AC–AC-verlies al in de gemeten stage-curve. Extra 0,94×0,94 is dan dubbeltelling.

| | Was | Nu |
|---|-----|-----|
| charge/discharge stages | 500/0,88 · 2400/0,93 · 3000/0,92 · 7200/0,91 | ongewijzigd |
| `dc_to_bat` / `bat_to_dc` | **0,94 / 0,94** | **1,0 / 1,0** |
| model-RTE @7200 W | ~73% | ~83% |
| gemeten RTE | ~83,7% | leidend |
| `cycle_cost` | 0,005 €/kWh | ongewijzigd |

Vraag blijft open: als het na ~84% RTE + cycle_cost nog loont om ’s nachts te laden voor dure uren, plant minimize cost dan ook stevig vullen en daarna P1≈0 (huis uit de accu), of blijft hij bewust “halfvol / net-handel”?

Thanks — Hemertje

---
