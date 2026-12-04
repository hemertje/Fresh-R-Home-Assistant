# Tweakers — antwoord aan @storeman (winterbuffer / vul-in-dal)

Plakbaar bericht:

---

@storeman Dank voor je reactie — en terecht dat je eerst even goed moest inlezen. Ik denk dat ik mijn probleem iets te kort (of te “PV-achtig”) had opgeschreven. Even in lekentaal + met een voorbeeld, zodat helder is wat ik wél en níet bedoel.

**Wat ik níet bedoel**
Niet: “de zon kan tegenvallen, dus laad ik preventief extra bij om dat weg te poetsen.”
Eens met jou: je zit gegarandeerd naast de werkelijkheid; dat “corrigeren/compenseren” in het model is geen doen. Als dat kon, hoorde het in betere parameters/prognose, niet in een aparte noodgreep.

**Wat ik wél bedoel**
Bij mij loopt de **inschatting achter** op wat er écht aankomt. Baseload / WP-vraag / “hoe koud wordt het” leunen zwaar op historie (orde van ~28 dagen). Na een milde periode + plots een koude/donkere knik plant DAO nog alsof het “vorige weken” is. Gevolg dat ik hier vaak zie:

- huis + warmtepomp trekken **van het net**;
- terwijl er in de **goedkope daluren** wél ruimte was om de accu te vullen;
- en overdag vaak nog PV is om bij te laden — mits de accu ’s nachts/’s ochtends niet “te zuinig” was gepland.

Dus niet: forecast-fout inhalen.
Wel: **traagheid van de wintervraag** → te weinig bufferdiscipline → onnodige import, terwijl dal + later PV beschikbaar waren.

**Voorbeeld (versimpeld)**
Stel: drie milde weken, weinig WP-uren. Accu en planning “wennen” daaraan.
Dan komt er 2–3 dagen kou + weinig zon.

- Wat er gebeurt: DAO heeft nog geen “koude historie” in de benen → buffer blijft te leeg/stil → ’s avonds/’s ochtends **import** voor huis/WP.
- Wat ik liever zie: in de **goedkoopste dalen** gericht bijladen (niet per se blind 100 %), overdag nog ruimte voor PV, en buiten het dal huis/WP **bij voorkeur uit de accu** i.p.v. van het net — zolang er genoeg SoC is.

Terugleveren als de zon tóch meezit is een mogelijke bijwerking; dat snap ik. Voor mij weegt “minder koude-import na milde weken” zwaarder dan die perfecte match. Saldering dempt teruglever nu nog, maar de kern is: ik wil geen parallelle EMS, alleen iets meer **winter-buffergedrag** bovenop minimize cost.

**Vraag aan jou**
Jij noemde o.a. een (dynamisch) hogere **optimal lower level** met lage penalty en in donkere dagen **PV-vermogen/yield** lager. Dat klinkt als “bestaande DAO-functionaliteit”, precies wat ik wil gebruiken i.p.v. iets nieuws te bouwen.

Kun je vanuit jouw visie schetsen **hoe** ik met die bestaande knoppen mijn gewenste gedrag krijg:

1. in goedkope **daluren** de buffer vullen (niet per se 100 %);
2. buiten het dal huis/WP **bij voorkeur uit de accu** i.p.v. import;
3. overdag nog **ruimte** houden om met PV bij te laden;
4. juist in die overgang milde weken → koude/donkere knik (historie loopt achter)?

Welke settings / volgorde / typische waarden zou jij als eerste proberen — en waar houdt stock DAO volgens jou op, zodat dit gedrag niet meer haalbaar is zonder iets extra’s?

Herken je dit patroon (milde weken → koude/donkere knik → import terwijl er daluren waren) ook bij jezelf thuis, of speelt het bij jullie weinig door een andere setup (minder WP, andere buffer, andere strategie)? Dan weet ik beter of dit een algemeen winterding is of vooral mijn meetpunt.

Kort: jij las “extra laden voor PV-tekort”; ik bedoelde “historie loopt achter op een koude knik → import i.p.v. dal vullen + huis uit de accu.” Als die herformulering klopt: hoe voer ik dat uit met wat DAO nu al kan?

---
