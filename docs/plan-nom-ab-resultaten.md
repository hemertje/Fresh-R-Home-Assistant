# Plan: NoM A/B-resultaten (arm A v3 vs arm B Gielz SM)

**Doel:** objectieve uitslag van de A/B-proef die sinds 2026-10-10 draait (`dao_nom_ab_auto`), zodat we auto-wisselen kunnen stoppen en één arm vastzetten.

**Klaar-als:**
1. Tabel met ≥3 beoordeelbare dagen per arm (of expliciet: te weinig data → verlengen).
2. Per arm: mediane |P1|, % tijd binnen ±100 W, v3-wissels/dag, Gielz-relais/dag, beoordeelbare balance-minuten.
3. Secundair: idle-import bij DAO Uit (Standby vs idle-NoM) — relevant voor wintergedrag.
4. Besluit: **B vast** / **A vast** / **verlengen** / **v3.1 eerst**, met één zin waarom.
5. Artefact: `docs/nom-ab-uitslag-YYYY-MM-DD.md` + `dao_nom_ab_auto` actie uitgevoerd of bewust open gelaten.

Bronprotocol: [plan-nom-ab-gielz-native.md](file:///Users/hemertje/Projects/DAO-Algemeen/docs/plan-nom-ab-gielz-native.md) §3.

---

## Context (nu)

| Feit | Stand |
|------|--------|
| Auto | `dao_nom_ab_auto` = on |
| Regel | even dag = B (SM), oneven = A (v3) |
| Vandaag (5 dec) | arm A |
| Daglog | 23:58: arm + v3-wissels + Gielz-relais |
| Originele meetduur | 3 dagen/arm; proef loopt veel langer zonder uitslag |

P1-sensor voor analyse: `sensor.homewizard_p1_power` (live ok).

---

## Aanpak (gekozen)

**Offline herberekening uit HA-history** over de laatste 14–28 dagen, zelfde filters als 8 okt:

Beoordeelbaar balance-venster alleen als:
- `dao_balance_switch` = on
- `dao_set_operation_mode` = Aan
- SoC total tussen **15–95%**
- Arm die dag: uit `dao_nom_gielz_native` history (of kalender even/oneven als proxy als history gat)

Metrieken per venster → aggregatie per arm:

| Metriek | Bron |
|---------|------|
| mean / median \|P1\| | `sensor.homewizard_p1_power` (hoge resolutie waar recorder het heeft) |
| % binnen ±100 W | idem |
p95 \|P1\| | idem |
| v3-wissels | `counter.dao_nom_mode_switches_today` via 23:58-log + history |
| Gielz-relais | `sensor.zendure_relay_switches_today` via 23:58-log |
| Idle bij DAO Uit | P1 mean wanneer mode=Uit & SoC>15%: A verwacht hoog (Standby), B lager (SM) |

**Beslisregel (canoniek uit plan):**
- Arm **B wint** als mediane \|P1\| ≤ 1,20 × mediane A **én** wissels/relais duidelijk lager.
- Anders: A behouden of v3.1 + B herproef.
- **Uitbreiding:** als B op idle-Uit structureel minder import heeft (≥30% lager mean \|P1\| bij Uit), weegt dat mee als winter-voordeel — ook als balance-NoM gelijk is.

**Afgewezen alternatief:** alleen op 23:58-logs beslissen (te grof; geen P1-kwaliteit). Logs wel als snelle pre-scan.

---

## Stappen

| # | Codewoord | Scope | Bewijs |
|---|-----------|-------|--------|
| 1 | *ab-data* | Inventaris: dagen met arm A/B, balance-minuten, SoC-band, recorder-dekking P1 | tabel dagen + minuten |
| 2 | *ab-score* | Bereken KPI’s per arm (script of notebook in DAO-Algemeen `scripts/`) | raw cijfers + uitsluitingen |
| 3 | *ab-idle* | Secundaire score DAO Uit / Standby vs SM | idle-import A vs B |
| 4 | *ab-besluit* | Schrijf uitslag-doc + aanbeveling | `docs/nom-ab-uitslag-…md` |
| 5 | *ab-vast-b* of *ab-vast-a* of *ab-verleng* | Zet `dao_nom_ab_auto` uit + arm vast, of laat auto aan met einddatum | HA state + backup |

Fence: stappen 1–4 **read-only**. Stap 5 alleen na jouw codewoord (afspraak 8).

---

## Risico’s

1. **Te weinig beoordeelbare balance-tijd** (DAO Uit, SoC vol/leeg, EV) → uitslag ongeldig; dan verlengen of geforceerde Aan-vensters.
2. **Recorder downsample** → “±100 W”-score te optimistisch/pessimistisch; noem resolutie in rapport.
3. **Confounders** (watchdog-Uit, SM-imbalance-guard, arm-wissels midden in storingen 4 dec) → die dagen markeren / uitsluiten.
4. **Kalender-proxy ≠ werkelijke arm** als handmatig geschakeld → altijd `gielz_native` history leidend.
5. **Idle-NoM alleen op B** verandert winter-uitkomst; niet verwarren met balance-NoM-kwaliteit.

---

## Voor / tegen gekozen aanpak

| | |
|--|--|
| **Voor** | Herhaalt 8-okt-methode; beslisregel al afgesproken; idle-metriek dekt jouw netimport-klacht |
| **Tegen** | Kost één analyse-ronde; recorder kan gaten hebben |
| **Afgewezen** | Alleen daglogs / buikgevoel — geen P1-bewijs |

---

## Verify

Na *ab-score*:
- Minstens één positief en één negatief venster handmatig spot-checken (P1-plot vs cijfer).
- Arm-labels kloppen met logbook “Arm vandaag” / “NoM A/B dag”.

Na *ab-vast-\**:
- `dao_nom_ab_auto` = off
- `dao_nom_gielz_native` = gekozen arm
- Geen wissel om 00:05 volgende nacht
