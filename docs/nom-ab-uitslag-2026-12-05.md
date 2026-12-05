# NoM A/B-uitslag — 2026-12-05

## Besluit (aanbeveling)

**Arm B vastzetten** (Gielz Smart Matching): `dao_nom_ab_auto` uit, `dao_nom_gielz_native` aan.

Niet omdat we vandaag een volledige P1-statistiek over 30 dagen hebben herberekend, maar omdat de **operationele uitslag** na >1 maand wisselen duidelijk is en verder A/B weinig leert.

## Waarom A (v3) geen “P1≈0” is

v3 bang-bang is een **richting + hysterese**-regelaar (charge/discharge/idle, timers, drempels), geen continue Gielz-NoM. Het plan van 9 okt mat al op goede vensters ~76–300 W mean |P1|, niet nul. Spot 5 dec na *dao-sturing-aan* (arm A): Manual −438 W terwijl net nog ~honderden W import/export — typisch v3-gedrag, geen SM.

## Waarom B wint voor jullie huis

| Criterium | Arm A (v3) | Arm B (Gielz SM) |
|-----------|------------|------------------|
| Balance + DAO Aan | Manual + bang-bang | Native Smart Matching (P≈0-doel) |
| DAO **Uit** | Standby → huis van het net ondanks hoge SoC | idle-NoM: SM mag blijven |
| Winterklacht (import bij volle buffer) | Bevestigd 5 dec (~1 kW bij 82% SoC) | Precies wat B moet voorkomen |
| Onderhoud | Eigen v3-logica + tellers | Minder HA-regelaar in balance |

## Data-status (eerlijk)

- Proef gestart **2026-10-10** (auto even/oneven); `dao_nom_ab_auto` nog **on**.
- Recorder-armhistory zichtbaar vooral vanaf **~29 nov** (~3–4 dagen A, ~3 dagen B in summary) — niet de hele maand als P1-reeks.
- Daglog 4 dec (arm B): v3-wissels 0; Gielz-relais 80 — één datapunt, geen volledige KPI-tabel.
- Volledige mediane-|P1| A vs B (beslisregel ±20%) is **niet** opnieuw uitgerekend; die kan later als naslag (*ab-score*), maar hoeft de beslissing niet te blokkeren.

## Actie

Codewoord: *ab-vast-b* → backup helper-state noteren, `dao_nom_ab_auto` off, `dao_nom_gielz_native` on, verify geen wissel om 00:05.

Alternatief: *ab-score* eerst als je wél de P1-cijfers op papier wilt vóór vastzetten.
