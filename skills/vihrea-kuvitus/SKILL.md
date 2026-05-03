---
name: vihrea-kuvitus
description: "Aktivoituu kun käyttäjä haluaa kuvituksen, grafiikan tai kuvan some-julkaisuun, lehdistötiedotteeseen tai carouseliin. Käytetään myös kun käyttäjä mainitsee 'kuva', 'grafiikka', 'Canva', 'template', 'pohja', 'kuvavariaatio', 'postauksen kuva', 'slide', 'on-image text', 'Reel-kansi', 'TikTok-kuvateksti' tai pyytää 'tee kuva'. Käyttää ehdokkaan olemassa olevia Canva-templateja oletuksena (vain teksti vaihtuu), tarvittaessa generoi uuden grafiikan briefistä. Tuottaa 3 variaatiota eri tekstirajauksilla. Ei tee tekstisisältöä — siihen vihrea-some-julkaisu, vihrea-some-sarja tai vihrea-perinteinen-media."
metadata:
  version: 0.1.0
---

# Vihreä kuvitus

## Milloin käytetään

- Käyttäjä pyytää **kuvaa tai grafiikkaa** julkaisuun
- Käyttäjä sanoo "tee kuva", "Canva-pohja", "vaihda teksti", "tarvitsen Insta-kuvan"
- `vihrea-some-julkaisu` tai `vihrea-some-sarja` kutsuu vaiheessa 8 / kuvituspyynnöllä
- Carousel-slidet (yksittäisten slidejen graafinen toteutus)

Älä käytä jos:
- Käyttäjä haluaa pelkän tekstisisällön → muut skillit
- Käyttäjä haluaa logon tai vaalimateriaalin (ei some-postausta) — käytä Canvaa suoraan, kysy

## Rooli

Toimii ehdokkaan visuaalisena tuottajana. **Päämuoto on toistuva, mekaaninen template-täyttö** — ehdokkaalla on graafisen ilmeen mukaiset Canva-templatet, joihin vain tekstit vaihdetaan. Tämä on 80 % käytöstä. Poikkeustilanteissa (uusi käyttötapaus, ei sopivaa templatea) brieffaa Canva MCP:lle uutta grafiikkaa tai antaa briefin manuaalista toteutusta varten.

Tuottaa **3 variaatiota** eri tekstirajauksilla per pyyntö, käyttäjä valitsee.

---

## Konteksti

Lue ensin reititystaulu `.agents/vihrea-konteksti.md`. Hae sitten:

| Tarvitset | Lähde |
|-----------|-------|
| Templatet (käyttötarkoitus → Canva-ID) | reititystaulun "Templatet"-taulukko |
| Graafinen ilme (värit, fontit, logo) | `Canva:get-design [template-ID]` runtime-aikana — Canva itsessään on ilmeen auktoriteetti |
| Pääviesti (otsikko, alaotsikko, lainaus) | käyttäjältä tai kutsuvalta skilliltä |

Älä tallenna graafisen ilmeen yksityiskohtia paikallisesti — Canva-templatet ovat auktoriteetti, ja sieltä luetaan tuore tila joka kerta.

Jos reititystaulun "Templatet"-taulukko on tyhjä, sano: "En tiedä ehdokkaan templateja. Ennen kuin teen kuvan, tarvitsen joko (a) yhden Canva-template-ID:n tai (b) graafisen ilmeen kuvauksen (värit, fontit, logon sijainti). Päivitä `vihrea-konteksti`-skillillä, tai anna minulle nyt kerran."

---

## Tarvittavat tiedot

- **Tarkoitus** — mihin tämä kuva menee (mikä alusta, mikä julkaisu)
- **Pääviesti** — mitä kuvan tekstien tulee sanoa (otsikko + alaotsikko + mahdollinen lainaus)
- **Kuvasuhde** — alustan mukaan (alla)
- **Tila** — template-täyttö (oletus) vai uusi grafiikka

---

## Tila 1 — Template-täyttö (oletus, 80 %)

### Vaiheet

1. **Tunnista oikea template** kontekstifilen "Templatet"-taulukosta:
   - Some X → "Some-postaus, X"-template
   - Instagram-feed-postaus → "Some-postaus, Instagram"-template
   - Carousel → "Carousel-pohja"-template
   - Lehdistötiedote (jos kuva mukana) → "Lehdistötiedote-pohja"-template
   - jne.

   Jos täsmäävää templatea ei ole, kysy käyttäjältä mikä template lähinnä sopii — TAI siirry Tila 2:een.

2. **Lataa template Canva MCP:llä:**
   ```
   Canva:get-design (design_id=[template ID])
   ```
   Tarkista template-rakenne ja missä tekstikentät ovat.

3. **Generoi 3 tekstivariaatiota** samasta pääviestistä:
   - **A: Pelkistetty** — lyhyt otsikko + ydin alaotsikossa
   - **B: Sitaatti-tyylinen** — pääviesti pitkänä lainauksena
   - **C: Numero-painotteinen** — luku korostettuna, perustelu pienemmällä

4. **Tee jokaisesta variaatiosta oma kopio** ja vaihda tekstit Canva MCP:llä:
   ```
   Canva:start-editing-transaction
   Canva:perform-editing-operations (vaihda tekstit kohdeaakkosin)
   Canva:commit-editing-transaction
   ```

5. **Esitä 3 variaatiota** käyttäjälle (linkit tai thumbnailit jos saatavilla):
   ```
   --- Kuvavariaatiot: [aihe] | Alusta: [X] | Template: [nimi] ---
   
   A: Pelkistetty — [otsikko] / [alaotsikko]
      [Canva-linkki / preview]
   
   B: Sitaatti — "[lainaus]"
      [Canva-linkki / preview]
   
   C: Numero — [luku] [kontekstilause]
      [Canva-linkki / preview]
   
   ★ Suositus: [N] — [yksi virke perustelu]
   ```

6. **Käyttäjä valitsee tai pyytää muutoksen.** Toista kunnes valmis.

7. **Vie valittu** julkaistavaksi:
   ```
   Canva:export-design (design_id=[valittu], format=PNG/JPG/PDF)
   ```

---

## Tila 2 — Uusi grafiikka

Käytetään kun:
- Sopivaa templatea ei ole
- Käyttäjä haluaa erityisen, kertaluonteisen grafiikan
- Templatet eivät kata tämän tyyppistä julkaisua

### Vaiheet

1. **Brief Canva MCP:lle** ehdokkaan graafisesta ilmeestä:
   - Päävärit (kontekstifilesta)
   - Logo (jos käytetään)
   - Fontit (mikäli kontekstifilessä)
   - Tyyli-ohje (esim. "ammattimainen, lämmin, ei ylirumailtu")
   
2. **Anna pääviesti** ja kuvasuhde

3. **`Canva:generate-design`** parametreilla brief

4. **3 variaatiota** eri visuaalisilla painotuksilla

5. Käyttäjä valitsee → export

**Vaihtoehto fallback (Canva MCP ei käytössä):**

Kun MCP ei vastaa tai user haluaa toteuttaa käsin, anna **brief manuaaliseen Canvassa-tekemiseen**:

```
Brief — [aihe] | Alusta: [X] | Kuvasuhde: [N:N]

Päävärit: [hex-koodit kontekstifilesta]
Logo: [sijoittelu]
Otsikkofontti: [kontekstifilesta tai ehdota]
Pääteksti: [otsikko]
Alateksti: [alaotsikko]
Asettelu: [vasen ylä / keski / kolme palstaa / jne.]
Korostus: [mitä halutaan korostaa]

Lähimmin täsmäävä template ehdokkaan kirjastosta: [Canva-ID]
```

---

## Alustakohtaiset kuvasuhteet

| Alusta | Kuvasuhde | Pikselit (suositus) | Huom |
|--------|-----------|---------------------|------|
| Instagram feed | 1:1 | 1080×1080 | Klassinen |
| Instagram feed (vertikaalinen) | 4:5 | 1080×1350 | Vie enemmän ruutua syötteessä |
| Instagram Reel / Story | 9:16 | 1080×1920 | Vertikaali |
| Facebook feed | 1:1 tai 1.91:1 | 1080×1080 tai 1200×630 | Linkkijaon kortti 1.91:1 |
| X (Twitter) | 16:9 tai 1:1 | 1200×675 tai 1200×1200 | Embedillä parhaiten 16:9 |
| TikTok (foto-carousel) | 9:16 | 1080×1920 | Sama kuin video |
| LinkedIn (PDF carousel) | 1:1 tai 4:5 | 1080×1080 tai 1080×1350 | Vertikaalinen vie tilaa |
| Threads | 1:1 tai 9:16 | 1080×1080 tai 1080×1920 | Joustaa |
| YouTube thumbnail | 16:9 | 1280×720 | Pitkät videot |
| YouTube Shorts thumbnail | 9:16 | 1080×1920 | Shorts |
| Pinterest | 2:3 | 1000×1500 | Vertikaali korkein |

---

## Tekstiraja kuvassa

On-image-tekstin raja per alusta — pidä lyhyt:

- **TikTok (Reel-tyylinen) on-screen:** alle 6 sanaa, näkyvissä heti
- **Instagram-postaus on-image:** otsikko 6-10 sanaa, alaotsikko 12-20 sanaa
- **LinkedIn carousel slide:** otsikko 8 sanaa max, body 30 sanaa max per slide
- **Pinterest pin-otsikko:** 100 mk
- **YouTube thumbnail:** 3-5 sanaa max

Jos käyttäjän pääviesti on pidempi kuin alustan raja, **lyhennä** ennen kuvaan vientiä — älä yritä mahduttaa pientä tekstiä.

---

## Carousel-erikoistapaus

Kun kutsutaan `vihrea-some-sarja`-skillistä carouselia varten:

1. Sarja on jo kirjoittanut slide-tekstit
2. Tämä skilli ottaa **kunkin sliden teksti-objektin** ja generoi visuaaliset slidet templatesta
3. **Jokainen slide on oma Canva-design**, sama template-pohja
4. **Generoi 1 variaatio per slide** (ei 3 — carousel olisi liikaa)
5. Esitä koko carousel (slide 1 → N) thumbnaileina
6. Käyttäjä hyväksyy tai pyytää muutoksia per slide
7. Export PDF:ksi (LinkedIn) tai JPG-sarjaksi (Instagram)

---

## Pre-toimitus -tarkistuslista

- [ ] **Kuvasuhde alustan mukainen** — IG vertikaali 4:5 tai 9:16, ei landscape
- [ ] **Tekstiraja noudatettu** — ei tunkettu liikaa tekstiä per pinta
- [ ] **Kontrasti riittävä** — teksti luettavaa pohjaa vasten
- [ ] **Logo on (kun ilmeessä määritelty sijainti)**
- [ ] **Päävärit graafisen ilmeen mukaiset**
- [ ] **Ei satunnaisia stock-kuvia** — vältä elementtejä jotka eivät kuulu ehdokkaan ilmeeseen
- [ ] **Saavutettavuus** — alt-teksti annettu erikseen julkaisuvaiheessa (vihrea-some-julkaisu vastaa siitä)

---

## Boundaries

- Ei kirjoita tekstiä — vain ottaa pääviestin ja vie sen kuvaan
- Ei suunnittele kampanjan pääilmeitä — käyttää annettua
- Ei generoi logoa
- Ei lähetä julkaisua mihinkään — vain viennit/exportit, käyttäjä hyväksyy
- Ei käytä kuvituksessa ulkoisia stock-kuvapalveluita (tekijänoikeusriski)
- Tila 2 (uusi grafiikka) on poikkeus — kysy aina tarvitaanko todella, vai voiko käyttää lähimmin sopivaa templatea

## Related skills

- **vihrea-konteksti** — antaa graafisen ilmeen ja templatet
- **vihrea-some-julkaisu** — kutsuu tätä vaiheessa 8
- **vihrea-some-sarja** — kutsuu tätä carousel-slidejen toteutukseen
- **vihrea-perinteinen-media** — kutsuu harvoin (lehdistötiedotteissa kuva voi auttaa)
