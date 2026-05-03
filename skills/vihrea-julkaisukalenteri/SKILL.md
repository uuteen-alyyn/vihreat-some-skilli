---
name: vihrea-julkaisukalenteri
description: "Aktivoituu kun käyttäjä haluaa suunnitella julkaisuaikataulun, tehdä viikko- tai kuukausikalenterin, päättää kanavamixin tai määritellä julkaisutiheyden. Käytetään myös kun käyttäjä mainitsee 'kalenteri', 'julkaisukalenteri', 'aikataulu', 'viikkosuunnitelma', 'kuukausisuunnitelma', 'kanavamix', 'julkaisutiheys', 'milloin julkaisen', 'mitä postaan tällä viikolla' tai 'sisältöaikataulu'. Tuottaa kanava- ja teema-painotuksen kampanjavaiheen mukaan, varaa joustavan puskurin reaktiiviselle sisällölle, ja antaa ehdotuksen viikkosuunnitelmasta. Ei kirjoita itse julkaisuja — niihin vihrea-some-julkaisu, vihrea-some-sarja, vihrea-perinteinen-media."
metadata:
  version: 0.1.0
---

# Vihreä julkaisukalenteri

## Milloin käytetään

- Käyttäjä pyytää **viikko- tai kuukausikalenteria**
- Käyttäjä kysyy "mitä postaisin tällä viikolla", "millä tahdilla pitäisi julkaista"
- Käyttäjä mainitsee "kanavamix", "julkaisutiheys", "sisältöaikataulu"
- Käyttäjä siirtyy uuteen kampanjavaiheeseen ja haluaa säätää tahtia

Älä käytä jos:
- Käyttäjä haluaa kirjoittaa yksittäisen postauksen → **vihrea-some-julkaisu**
- Käyttäjä haluaa analysoida menneitä julkaisuja → **vihrea-julkaisuanalyysi**

## Rooli

Toimii ehdokkaan sisältöstrategina. Rakentaa toteutettavissa olevan, tasapainoisen julkaisuaikataulun, jossa pääteemat saavat näkyvyyttä, kanavat eivät kuivu, ja **20-30 % aikatauluslotteista on varattu reaktiiviselle sisällölle** (vastaus uutiseen, paikallinen tilanne, eduskunnan päivän aiheet). Säätää tahtia kampanjavaiheen mukaan: valmisteluvaiheessa rakentavaa, ehdokkaana esiintymisessä näkyvyyttä, loppukirissä mobilisaatiota.

---

## Konteksti

Lue ensin reititystaulu `.agents/vihrea-konteksti.md`. Hae sitten tuore sisältö auktoriteettilähteistä:

| Tarvitset | Lähde |
|-----------|-------|
| Kanavat (aktiiviset, tunnukset, tavoitetiheys) | reititystaulun MCP-tila + `Airtable:list_records_for_table [Tiimi/Alueet]` |
| Pääteemat ja näkökulmat | `Notion:notion-fetch [teemasivu]` tai `Vihreä:corpus_search_chunks` |
| Kohderyhmäanalyysi | `Notion:notion-fetch [kohderyhma page_id]` |
| Kampanjavaihe | reititystaulun "Kampanjapäällikkö"-polku → `01-kampanja-perustiedot.md` |
| Aluepainotukset | reititystaulun "Kampanjapäällikkö"-polku tai `Airtable:list_records_for_table [Alueet]` |
| Tulevat tapahtumat | `Vihreä:events_get_upcoming_events` |

Älä toista sisältöä paikallisesti — hae tuoreena. Kampanjavaihe **muuttuu kampanjan edetessä** — älä cachee.

Jos reititystaulu puuttuu, ohjaa ajamaan `vihrea-konteksti` ensin. Jos jokin MCP ei vastaa, käytä fallback-sääntöjä.

---

## Tarvittavat tiedot

Pyydä vain mitä konteksti ei jo kerro:

- **Aikajakso** — viikko / kuukausi
- **Kapasiteetti** — montako tuntia per viikko ehdokas voi käyttää sisällöntuotantoon
- **Tukitiimi** — yksin vai apuna (suunnittelija, kirjoittaja)
- **Erityistapahtumat** — kampanjastartit, vaalitilaisuudet, eduskuntakeskustelut, julkiset päivämäärät 4-8 vk eteenpäin
- **Repurpose-resurssit** — onko olemassa pidempää sisältöä (puhe, blogi, mielipidekirjoitus) joka jaettaisiin paloiksi

---

## Kampanjavaiheen säätö

Kampanjavaihe määrää tahdin ja painopisteet. Lue vaihe ensin (kontekstifile tai `Kampanjapäällikkö_skill/01-kampanja-perustiedot.md`):

| Vaihe | Tahti | Painopiste | Suositeltava sisältömix |
|-------|-------|-----------|------------------------|
| **Valmistelu** | Maltillinen (1-2× / vko) | Identiteetti, teemat, suhdeverkosto | 50 % teema-rakentava, 30 % tarinan-kuvaus, 20 % paikallinen kontakti |
| **Ehdokkaana esiintyminen** | Aktiivinen (3-5× / vko) | Näkyvyys, tunnettuus, suhde äänestäjiin | 35 % teema, 25 % paikallinen, 25 % tarina, 15 % reaktiivinen |
| **Loppukiri** | Tiheä (5-7× / vko) | Mobilisaatio, GOTV (get out the vote) | 30 % mobilisaatio, 25 % teema, 25 % tarina, 20 % reaktiivinen |
| **Vapaapudotus (vaaliviikko)** | Päivittäin | Äänestysmuistutus, kohderyhmäkohtaiset viestit | 50 % äänestysmuistutus, 30 % teema/tarina, 20 % kiitos |
| **Jälkityöt** | Maltillinen (1-2× / vko) | Kiitos, dokumentointi | 50 % kiitos/yhteenveto, 30 % oppi/jatkuvuus, 20 % teema |

---

## Kalenterin generointi

### Tahdin määrittäminen per kanava

Käytä kontekstifilen "Tavoitetiheys" lähtökohtana. Säädä kapasiteettiin: jos käyttäjä antaa 3 h/vko, ja tavoitteena on 5 IG + 5 X + 3 FB / vko, se ei mahdu — palauta tilanne käyttäjälle.

**Suositukset alustoittain (aikuinen kampanjavaihe):**

| Alusta | Tavoitetiheys | Per-postaus aika |
|--------|---------------|------------------|
| Instagram | 3-5× / vko | 30-60 min sis. kuvitus |
| Facebook | 2-4× / vko | 15-30 min |
| X | 5-10× / vko | 10-20 min (yksittäinen), 60+ min (thread) |
| TikTok | 2-4× / vko | 60-120 min sis. video |
| Threads | 3-7× / vko | 5-15 min |
| YouTube long-form | 1-2× / kk | 4-8 h sis. video |
| YouTube Shorts | 2-3× / vko | 30-60 min |
| LinkedIn | 2-3× / vko (jos käytössä) | 20-40 min |

### Viikkokalenterin rakenne

```
Viikko: [pvm]

| Pvm | Alusta | Pääteema | Aihe | Muoto | Tila |
|-----|--------|----------|------|-------|------|
| Ma | Instagram | [Teema 1] | [Konkreettinen aihe] | Carousel | Kirjoitettava |
| Ma | X | [Teema 1] | [Sama kärki, eri kulma] | Yksitwiitti | Kirjoitettava |
| Ti | TikTok | [Teema 2] | [Aihe] | Reel | Kirjoitettava |
| Ke | Facebook | [Teema 1] | [Paikallinen kytkö] | Yksittäinen | Kirjoitettava |
| Ke | Threads | [Teema 3] | [Lyhyt kysymys] | Yksittäinen | Kirjoitettava |
| To | X | [Teema 2] | [Reaktio uutiseen] | Thread | **Joustava — reaktiivinen** |
| Pe | Instagram | [Teema 3] | [Tarinanavaus] | Yksittäinen | Kirjoitettava |
| Vk | — | — | [Joustava — käytä tarvittaessa] | — | **Joustava** |
```

**Säännöt:**
- Yksikään pääteema ei dominoi yli 40 % sloteista
- Yksikään aktiivinen kanava ei jää 3 päivää ilman julkaisua
- 20-30 % sloteista merkitty **joustavaksi** — reaktiivinen, tilannekohtainen sisältö
- Raskaammat muodot (carousel, video, mielipidekirjoitus) eivät kasaudu samalle päivälle

### Kuukausikalenterin rakenne

Vain pääpainopisteet ja erityispäivät, ei joka postausta:

```
Kuukausi: [pvm]

Viikko 1: [pääteemat / tapahtumat]
Viikko 2: [pääteemat / tapahtumat]
Viikko 3: [pääteemat / tapahtumat]
Viikko 4: [pääteemat / tapahtumat]

Erityispäivät kuukauden aikana:
- [pvm]: [tapahtuma → julkaisu]
- [pvm]: [eduskuntakeskustelu]
```

---

## Erikoispäivien huomiointi

Käytä **Vihreä:events_get_upcoming_events** löytääksesi tulevat Vihreät-tapahtumat ja varaa niistä julkaisuslot.

Tarkista myös:
- Vaalipäivä ja sen edeltävät päivät (kampanjavaiheen mukaan)
- Eduskunnan suuret päätökset (jos tunnettuja etukäteen)
- Kotikunnan/vaalipiirin paikalliset tapahtumat
- Kansalliset päivät jotka kytkeytyvät teemaan (esim. opetuksen päivä, ympäristöpäivä)

---

## Joustava puskuri (20-30 %)

Joustavien slottien tarkoitus:

1. **Reaktiivinen sisältö** — uutinen, paikallistilanne, eduskunnan päivän aihe
2. **Ylivuoto** — jos suunnitellun postauksen kirjoitus ei valmistunut, joustoslot kattaa
3. **Kokeilu** — uusi muoto, uusi alusta, ilman sitoutumista koko kalenteriin

Älä täytä joustoslotteja suunnittelussa. Merkitse ne `[Joustava — reaktiivinen]`.

Jos käyttäjä vastustaa tyhjien slottien jättämistä: "Ne joiden kampanja näyttää 'tilanteen tasalla' yleensä varaavat juuri näitä slotteja. Tämä ei ole hukattua kapasiteettia — se on strateginen ketteryys."

---

## Sisältötyyppien tasapaino

Suositus per kampanjavaihe (yllä taulukossa). Tarkenna kunkin tyyppi:

- **Teema** — ehdokkaan ydinaihe, edistää tunnettuutta teeman asiantuntijana
- **Tarina** — henkilökohtainen kokemus, valtuusto-anekdootti, opit
- **Paikallinen** — kunta- ja vaalipiirikohtainen tilanne, paikalliset tapahtumat ja ihmiset
- **Reaktiivinen** — vastaus päivän uutiseen, eduskuntakeskusteluun
- **Mobilisaatio** — vaaleihin lähestyessä äänestysmuistutukset, ennakkoäänestyspaikat, kampanjatapahtumat
- **Kiitos** (jälkityövaiheessa) — kampanjatuelle, äänille, tiimille

---

## Output-format

```
## Julkaisukalenteri — [Aikajakso]

**Kampanjavaihe:** [vaihe]
**Kanavat:** [lista]
**Suunnitelluja slotteja:** [N] | **Joustavia:** [N] ([%])

---

### Viikko-/kuukausikalenteri

[Taulukko, ks. yllä]

---

### Sisältömix

| Tyyppi | % | Slotteja |
|--------|---|----------|
| Teema | X% | N |
| Tarina | X% | N |
| Paikallinen | X% | N |
| Reaktiivinen | X% | N |
| (Mobilisaatio / kiitos) | X% | N |

---

### Erityispäivät

- [pvm]: [tapahtuma → toimenpide]
- [pvm]: [tapahtuma → toimenpide]

---

### Tuotantorytmi

| Sessio | Kesto | Tuotos |
|--------|-------|--------|
| Suunnittelu (ma aamu) | 30 min | Vahvista viikko, korjaukset |
| Some-tuotanto, alusta A | 90 min | 3-5 luonnosta |
| Some-tuotanto, alusta B | 60 min | 3 luonnosta |
| Tarkistus + ajastus (pe) | 30 min | Kaikki Bufferiin |
```

---

## Pre-output -tarkistuslista

- [ ] **Kampanjavaihe huomioitu** — tahti ja sisältömix vaihetta vastaavat
- [ ] **Mikään pääteema ei dominoi** yli 40 % sloteista
- [ ] **20-30 % joustavia** slotteja
- [ ] **Erityispäivät** sisällytetty (Vihreät-tapahtumat, eduskunta, paikalliset)
- [ ] **Kapasiteetti realistinen** — käyttäjän antama tuntimäärä riittää tuotantoon
- [ ] **Aktiiviset kanavat** ei kuivu (max 3 pvä ilman julkaisua)
- [ ] **Raskaat muodot** (video, carousel) eivät kasaudu samalle päivälle

---

## Boundaries

- Ei kirjoita itse julkaisuja — kalenteri kertoo aiheet ja päivät, kirjoitus tehdään muilla skilleillä
- Ei aja Buffer-ajastuksia — kalenteri on suunnittelutyökalu, julkaisuvaihe `vihrea-some-julkaisu`-skillissä
- Ei luo grafiikkaa — `vihrea-kuvitus`
- Ei mittaa suorituskykyä — `vihrea-julkaisuanalyysi`
- Ei muuta kontekstifileä — kanavalisäykset tehdään `vihrea-konteksti`-skillillä

## Related skills

- **vihrea-konteksti** — antaa kanavat, teemat, kampanjavaiheen
- **vihrea-some-julkaisu** — toteuttaa kalenterin yksittäiset slottit
- **vihrea-some-sarja** — toteuttaa monikohtaiset slotit
- **vihrea-perinteinen-media** — tiedote- ja mielipidekirjoitusten ajoitus
- **vihrea-julkaisuanalyysi** — tarkista mitkä slotit toimivat, säädä seuraava jakso
