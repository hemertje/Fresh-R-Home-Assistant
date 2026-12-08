# Tweakers — aanvulling @storeman (milde dag ~20 kWh)

Plakbaar:

---

@storeman Aanvullend, concreet voorbeeld van wat ik mis — ook op ‘warmere’ dagen:

Stel dagverbruik ~20 kWh (dus ruim binnen mijn ~24,5 kWh accu). Dan verwacht ik onder minimize cost roughly dit:

1. Één laadsessie in het goedkoopste dal, op hoog vermogen (~7 kW), tot de accu (bijna) 100% zit.
2. Daarna overdag/avond P1≈0 uit de accu’s (huis dekken, geen netto export nodig om de dag rond te komen).

Dus: één FILL → hoog SoC → balance/NoM-achtig gedrag tot de voorraad op is — niet twee laadsessies, niet halfvol blijven, niet vooral arbitrage/export.

Dat zie ik in de praktijk te weinig: geen duidelijke “één dal voltrekken tot vol”, en daarna ook niet consequent dat P1≈0-gedrag zolang er genoeg SoC is voor die ~20 kWh-dag.

Vraag: is dat precies het gedrag dat jij wél ziet bij minimize cost + salderen (tax_refund true) op zo’n milde dag? En als dat bij mij uitblijft — waar zou jij eerst kijken (prognose/baseload te laag, te weinig spread in het dal, SoC-target/reserve, balance alleen bij net≈0-slots, winter_buffer, executie vs plan, …)?

Thanks — Hemertje

---
