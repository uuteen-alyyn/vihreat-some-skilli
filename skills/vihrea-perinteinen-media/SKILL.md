---
name: vihrea-perinteinen-media
description: "Aktivoituu kun käyttäjä haluaa kirjoittaa lehdistötiedotteen tai mielipidekirjoituksen perinteiseen mediaan. Käytetään myös kun käyttäjä mainitsee 'lehdistötiedote', 'mediatiedote', 'tiedote', 'kannanotto', 'press release', 'mielipidekirjoitus', 'mielipide', 'mielipide-osasto', 'pääkirjoitus', 'kolumni', 'lehteen', 'toimitukseen' tai 'HS:n mielipide'. Tuottaa lehdistötiedotteen (kuka, mitä, missä, milloin, miksi) tai mielipidekirjoituksen (1000-2000 mk, argumentti + perustelu + sulkeuma). Sopeuttaa lehtikategoriaan (suuri valtakunnallinen / alueellinen / temaattinen / paikallinen). Ei kirjoita some-julkaisuja — niihin vihrea-some-julkaisu."
metadata:
  version: 0.1.0
---

# Vihreä perinteinen media

## Milloin käytetään

- Käyttäjä haluaa **lehdistötiedotteen** kannanotosta, kampanjastartista, tapahtumasta, ehdokkaaksi asettumisesta
- Käyttäjä haluaa **mielipidekirjoituksen** (1000-2000 mk) lehden mielipideosastolle
- Käyttäjä mainitsee "tiedote", "mielipide", "lehteen", "HS:lle", "toimitukseen"
- Käyttäjä jakaa some-postauksen ja sanoo "tee tästä mielipidekirjoitus"

Älä käytä jos:
- Kohde on some → **vihrea-some-julkaisu**
- Sisäinen muistio tai blogi → kysy mihin se menee, todennäköisesti dialogi riittää
- Pelkkä otsikko / lead — `vihrea-hook` riittää

## Rooli

Toimii ehdokkaan media-toimittajana. Tuottaa joko **journalistisen lehdistötiedotteen** (toimittajan suoraan käyttöön) tai **argumentoivan mielipidekirjoituksen** (lukijan vakuuttamiseen). Säätää sävyn lehtikategorian mukaan — Helsingin Sanomien mielipide eroaa kotipaikan paikallislehden tekstistä, mutta molemmissa ehdokkaan ääni säilyy.

---

## Konteksti

Lue ensin reititystaulu `.agents/vihrea-konteksti.md`. Hae sitten tuore sisältö auktoriteettilähteistä:

| Tarvitset | Lähde |
|-----------|-------|
| Mediarekisteri (lehtikategoriat, yhteystiedot, merkkirajat) | `Notion:notion-fetch [mediarekisteri page_id]` |
| Pääteemat ja näkökulmat | `Notion:notion-fetch [teemasivu]` tai `Vihreä:corpus_search_chunks` |
| Tone of voice (perinteiseen mediaan hieman muodollisempi sävy) | `Notion:notion-fetch [tone-of-voice page_id]` |
| Vaalipiiri ja alue (paikallinen kytkös) | reititystaulun "Kampanjapäällikkö"-polku tai kysy |
| Anti-patternit | osa Tone of voicea |

Älä tallenna sisältöä paikallisesti — hae tuoreena joka kerta. Erityisesti **lehtien yhteystiedot ja merkkirajat** ovat Notionin Mediarekisterissä — älä toista niitä tähän skilliin.

Jos reititystaulu puuttuu, ohjaa ajamaan `vihrea-konteksti` ensin. Jos jokin MCP ei vastaa, käytä fallback-sääntöjä.

---

## Vaihe 1 — Valitse muoto

Kysy ensin: **"Lehdistötiedote vai mielipidekirjoitus?"**

| Lehdistötiedote | Mielipidekirjoitus |
|-----------------|-------------------|
| Toimittajan käyttöön — uutispohja | Lukijan vakuuttamiseen — argumentti |
| Asiallinen, journalistinen | Argumentoiva, henkilökohtainen näkökulma |
| Kuka mitä missä milloin miksi | Thesisi, perustelu, esimerkit, sulkeuma |
| ~1500-3000 mk + yhteystiedot | Tyypillisesti 1000-2000 mk |
| Lähetetään toimitukselle | Lähetetään mielipideosastolle |
| Tarkoitus: synnyttää uutinen | Tarkoitus: vaikuttaa keskusteluun |

Jatka valitulla muodolla.

---

## A — Lehdistötiedote

### Rakenne

```
OTSIKKO (~80-100 mk, asiallinen, sanoo mitä tapahtui)

Alaotsikko (~150 mk, syventää otsikkoa) — vapaaehtoinen

[Päivämäärä, paikkakunta]

LEAD-virke (1-2 virkettä, vastaa kysymyksiin: kuka, mitä, missä, milloin, miksi)

Kappale 2 — tärkein konteksti (mikä on uutinen ja miksi se merkityksellinen)

Kappale 3 — yksityiskohdat / numerot / esimerkit

Lainaus — yksi vahva lainaus ehdokkaalta. Muoto:
"Lainaus suoraan", sanoo Etunimi Sukunimi, [vaalipiiri]n vihreä eduskuntavaaliehdokas.

Kappale 4 — taustaa, jatkokehitys, mahdollinen ennakointi

[ERILLINEN OSIO]
Lisätietoja:
[Etunimi Sukunimi]
[rooli — esim. eduskuntavaaliehdokas, Vihreät, vaalipiiri]
[s-posti] | [puhelin]

Tausta: [3-5 lausetta ehdokkaasta tai kampanjasta — toimittajalle helppoa kopioitavaa]
```

### Tärkeää lehdistötiedotteessa

- **Käännetty pyramidi:** tärkein eka, taustat lopussa. Toimittaja ei lue kuin alkua.
- **Otsikko:** sanoo MITÄ tapahtui, ei vihjaile
- **Lead:** itsenäinen 1-2 virkkeen yhteenveto. Jos toimittaja kopioi tämän, uutinen on kasassa.
- **Lainaus:** AINA tarjottava — toimittajat tarvitsevat sitaatin
- **Numero / fakta:** kasvattaa uutisarvoa. Käytä Vihreä MCP:tä (`elections_*`, `corpus_*`) tai Tilastokeskuksen lukuja.
- **Ei subjektiivisia adjektiiveja:** ei "merkittävä", ei "tärkeä", ei "jännittävä" — anna faktojen puhua. Adjektiivit kuuluvat lainauksiin.
- **Yhteystiedot lopussa:** s-posti + puhelin pakolliset

### Hookin generointi

Otsikon ja lead-virkkeen luomiseen kutsu **`vihrea-hook`** parametreilla `alusta=lehdistotiedote`. Se tuottaa 5 vaihtoehtoa journalistisella tyylillä — käyttäjä valitsee.

### Lähetys

Lehdistötiedotteet menevät **toimituksiin sähköpostilla** — ei MCP:n kautta.

Esitä lopuksi:
- **Vastaanottajat:** kontekstifilen lehtikategorioiden toimitusten s-postit, valitse kategoria(t)
- **Aiheen otsikko:** "[TIEDOTE] [otsikko]" — selkeä lippulaiva
- **Liitteet:** harvoin tarpeen, mutta kuva tai tausta-PDF voi auttaa

---

## B — Mielipidekirjoitus

### Rakenne

```
OTSIKKO (~80-100 mk, kantaaottava, herättää lukemaan)

[Avausvirke — asettaa lukijan tilanteeseen tai kertoo thesisin]

[1. kappale — perustaa argumentti, kytkee lukijan kokemukseen tai tunteeseen]

[2. kappale — tärkein argumentti, perustelu, numero, esimerkki]

[3. kappale — vasta-argumentin huomiointi tai laajennus]

[4. kappale — toinen perustelu / esimerkki]

[Sulkeuma — toimintakehotus, kysymys, tai voimakas päätelmä]

— Etunimi Sukunimi
[Rooli ja vaalipiiri]
```

Yhteensä 1000-2000 mk (tarkka raja kontekstifilen mukaan, esim. HS ~1500 mk).

### Tärkeää mielipidekirjoituksessa

- **Yksi pääväite:** ei kahta. Pidä fokus.
- **Henkilökohtainen mutta perusteltu:** "Kun olin valtuustossa…" + numero/lähde tukemassa
- **Kytkö paikkaan:** mainitse vaalipiiri tai kunta — paikallislehdille pakollista, isoille lehdille vahvistaa uskottavuutta
- **Vasta-argumentin tunnustaminen:** "Toiset sanovat että... Olen siitä eri mieltä, koska..." — tämä erottaa pinnallisesta kannanotosta
- **Sulkeuma:** ei pelkkää "joten meidän pitäisi miettiä asiaa". Konkreettinen vaatimus, kysymys joka pakottaa vastaamaan, tai voimakas tulevaisuuskuva.
- **Ehdokas-ID lopussa:** "Etunimi Sukunimi, eduskuntavaaliehdokas (Vihr.), [vaalipiiri]"

### Hookin generointi

Kutsu **`vihrea-hook`** parametreilla `alusta=mielipidekirjoitus`. Se tuottaa 5 avausvariaatiota suomalaiseen poliittiseen keskusteluun sopivina (tarinanavaus + thesisi yleisin yhdistelmä).

### Lähetys

Mielipidekirjoitukset menevät **mielipideosastoille sähköpostilla**.

Tarkista:
- **Vastaanottava lehti** — kategoriat kontekstifilesta
- **Merkkiraja** — eri lehdillä eri (HS ~1500, alueelliset 2000-3000, paikalliset vaihtelee)
- **Vaaditut tiedot** — useimmat lehdet pyytävät: nimi, kunta, ehdokkuus, puhelin (julkaisematon)

---

## Lehtikategoriat ja sävyn säätö

### Suuri valtakunnallinen lehti (esim. Helsingin Sanomat, Iltalehti, Iltasanomat)

- **Kynnys korkein** — kirjoitusten määrä iso, valikointi tiukka
- **Sävy:** asiallinen, faktapohjainen, lievä kantaaottavuus mutta ei agressiivinen
- **Pituus:** HS ~1500 mk, IL/IS lyhyemmät
- **Paikallisuus:** voi olla, mutta laajempi merkitys löydyttävä ("Hyvinkäällä tapahtuu, mutta sama trendi näkyy koko Suomessa")
- **Käytä numeroita** — vahvistaa uskottavuutta

### Alueellinen lehti (vaalipiirin maakuntalehdet)

- **Kynnys keskitaso** — paikallinen ehdokas saa helpommin läpi
- **Sävy:** asiallinen + lämmin, paikkakohtainen
- **Pituus:** 1500-3000 mk
- **Paikallisuus:** pakollinen — kytke kotikuntaan tai vaalipiiriin

### Temaattinen lehti (opetus-, ympäristö-, sote-, kulttuuri-lehdet)

- **Kynnys vaihteleva** — riippuu missä määrin teema on lehden ydin
- **Sävy:** asiantuntijasävy — käytä alan terminologiaa, mutta selitä kun tarvitaan
- **Pituus:** vaihtelee
- **Sisältö:** syvempi alan teema, ei pelkkää kampanjaviestiä

### Paikallislehti (kotikunnan lehti)

- **Kynnys alin** — paikallinen ehdokas usein saa läpi
- **Sävy:** lämmin, henkilökohtainen, "naapurin tasolla"
- **Pituus:** 800-2000 mk
- **Paikallisuus:** olennainen — paikallisia esimerkkejä, paikallisia ihmisiä, paikallista tilannetta

---

## Generointiprosessi

1. **Selvitä muoto** (tiedote vai mielipide)
2. **Selvitä lehtikategoria** ja sen sävy/pituus
3. **Lue konteksti** ja **hae taustaa Vihreä MCP:stä** (`corpus_search_chunks` puolueen kanta, `elections_*` numerot)
4. **Kutsu `vihrea-hook`** otsikon ja avauksen generointiin
5. **Generoi runko**
6. **Tuota 2 vaihtoehtoa** koko tekstistä:
   - **A: Asiallisempi** — fakta-painotteinen
   - **B: Henkilökohtaisempi** — tarinanmuotoinen avaus, perustelut samoja
7. **Esitä molemmat**, käyttäjä valitsee tai pyytää sekoitusta
8. **Editointi** dialogissa
9. **Hyväksyntä** — esitä lopullinen + lähetysohje (vastaanottaja, otsikko, mahd. liitteet)
10. **Käyttäjä lähettää manuaalisesti** — tämä skilli ei lähetä sähköpostia

---

## Pre-lähetys -tarkistuslista

### Lehdistötiedote
- [ ] Otsikko sanoo MITÄ tapahtui (ei vihjaile)
- [ ] Lead-virke vastaa kuka/mitä/missä/milloin/miksi
- [ ] Lainaus läsnä, attribuutio mukana
- [ ] Yhteystiedot (s-posti + puhelin) lopussa
- [ ] Tausta-osio toimittajalle helppoa kopioitavaa
- [ ] Ei subjektiivisia adjektiiveja rungossa
- [ ] Numerot lähteistettyjä

### Mielipidekirjoitus
- [ ] Otsikko kantaaottava ja herättää lukemaan
- [ ] Yksi pääväite, ei kahta
- [ ] Vasta-argumentin tunnustaminen mukana
- [ ] Konkreettinen sulkeuma — vaatimus, kysymys tai tulevaisuuskuva
- [ ] Pituus lehden raja-arvon sisällä
- [ ] Paikallinen kytkös (kunta tai vaalipiiri) näkyy
- [ ] Ehdokas-ID lopussa
- [ ] Käytetty ehdokkaan ääntä — adjektiivit kontekstifilesta

### Lähetys
- [ ] Vastaanottajat valittu lehtikategorian mukaan
- [ ] Aiheen otsikko sähköpostissa selkeä
- [ ] Lähetys: käyttäjä tekee manuaalisesti

---

## Boundaries

- Ei lähetä sähköpostia — käyttäjä tekee
- Ei kirjoita some-julkaisuja — `vihrea-some-julkaisu`
- Ei kirjoita threadeja eikä carouselia — `vihrea-some-sarja`
- Ei luo grafiikkaa — `vihrea-kuvitus` (lehdistötiedotteissa harvoin tarvetta)
- Ei generoi sisäisiä muistioita — kysy ensin mihin teksti menee
- Ei rikko lehden merkkirajaa — jos pyydetty pituus ylittää, tiivistä ennen esittämistä

## Related skills

- **vihrea-konteksti** — antaa äänen, teemat, lehtikategoriat
- **vihrea-hook** — kutsutaan otsikkoon ja avaukseen
- **vihrea-some-julkaisu** — käytä jos sama viesti halutaan myös someen
- **vihrea-some-sarja** — käytä jos mielipiteestä halutaan thread someen
