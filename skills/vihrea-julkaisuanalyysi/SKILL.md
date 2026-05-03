---
name: vihrea-julkaisuanalyysi
description: "Aktivoituu kun käyttäjä haluaa analysoida julkaisujen suorituskykyä, tunnistaa mikä toimii, suunnitella optimointia tai dokumentoida kokeiluja. Käytetään myös kun käyttäjä mainitsee 'analyysi', 'performance', 'mittarit', 'engagement', 'mitkä postaukset toimi', 'mitä toistaisin', 'optimointi', 'A/B-tulokset', 'kokeilut', 'oppi tai 'miksi tämä floppasi'. Kerää datan Bufferista (jos käytössä) ja yhdistää oppii Airtablen 'Some-kokeilut'-tauluun. Tuottaa Do More / Do Less -raportin ja kirjaa hypoteesit/tulokset jatkuvaan muistioon, jonka muut skillit voivat lukea uutta sisältöä luodessaan. Ei kirjoita uusia julkaisuja — niihin vihrea-some-julkaisu, vihrea-some-sarja."
metadata:
  version: 0.1.0
---

# Vihreä julkaisuanalyysi

## Milloin käytetään

- Käyttäjä pyytää **analyysiä** menneistä julkaisuista
- Käyttäjä kysyy "mitkä postaukset toimi", "mitä toistaisin", "miksi tämä floppasi"
- Käyttäjä haluaa kirjata **kokeilun** tai **opin** muistioon tulevaa varten
- Säännöllinen tarkastus (esim. viikko- tai kuukausi-loppu)
- Toinen vihrea-* -skilli kysyy "mitä on aiemmin toiminut tällä teemalla?" → tämä skilli vastaa muistion perusteella

Älä käytä jos:
- Käyttäjä haluaa kirjoittaa uutta sisältöä → muut skillit
- Käyttäjä haluaa tehdä viikkokalenterin → `vihrea-julkaisukalenteri`

## Rooli

Toimii ehdokkaan kampanjan **oppivana muistina**. Yhdistää kaksi tietoa:

1. **Buffer-data** — viime aikojen postausten metriikat (tavoittavuus, sitoutuminen, tallennukset, klikit)
2. **Airtable-kokeilumuistio** — kirjattu hypoteesi, mitä testattiin, mitä saatiin, mitä opittiin

Ja tuottaa **Do More / Do Less / Kokeile** -raportin, joka ohjaa seuraavia julkaisuja. Kirjaa uudet hypoteesit ja tulokset takaisin muistioon, jotta seuraavalla kerralla skilli on viisaampi.

Tämä on Anthropic Growth Marketing -tiimin "memory system that logs hypotheses and experiments" -mallin sovellus vaalikampanjaan.

---

## Konteksti

Lue ensin reititystaulu `.agents/vihrea-konteksti.md`. Hae sitten:

| Tarvitset | Lähde |
|-----------|-------|
| Buffer-tila (auki vai ei) | reititystaulun MCP-tila |
| Airtable Some-kokeilut -taulun ID | reititystaulun Airtable-rivi |
| Pääteemat ja kohderyhmä (analyysin painopiste) | `Notion:notion-fetch` reititystaulun page_id:iltä |
| Kampanjavaihe (vertailujakson rajaaminen) | reititystaulun "Kampanjapäällikkö"-polku |

Älä toista sisältöä paikallisesti.

Jos reititystaulu puuttuu, ohjaa ajamaan `vihrea-konteksti` ensin. Jos `Some-kokeilut`-taulu puuttuu Airtablesta, ehdota luontia (rakenne alla) tai siirry paikalliseen `.agents/kokeilut.md`-fallbackiin.

---

## Tarvittavat tiedot

- **Aikaikkuna** — viime viikko / kuukausi / 30 pv / koko kampanja
- **Painopiste** — yleinen katsaus / tietty teema / tietty kanava / tietty kokeilu
- **Sample-koko** — minimi 5 julkaisua hyödylliseen analyysiin, alle 5 vain "alustava signaali"

---

## Datan kerääminen

### Polku A — Buffer käytössä

Pull-järjestys:

1. **`Buffer:list_posts`** — palauta viimeisten N päivän julkaisut (oletus 30)
2. **`Buffer:get_post_analytics`** per julkaisu — impressionit, tykkäykset, kommentit, jaot, tallennukset, klikit, profiilikäynnit
3. **`Airtable:list_records_for_table`** (`Some-kokeilut`-taulu, jos olemassa) — aiemmat hypoteesit ja niiden tulokset

Yhdistä metriikat ja kokeilumuistio. Vältä raakojen lukujen esittämistä — tulkitse ja kontekstualisoi.

### Polku B — Buffer ei käytössä

Pyydä käyttäjältä manuaalista syöttöä:

> "Tarvitsen julkaisujen metriikat analyysiin. Voit jakaa joko:
> - Kuvan analytiikkasivulta (Buffer / Meta Suite / X Analytics)
> - CSV-exportin
> - Manuaalinen syöttö taulukkona alla
>
> **Manuaalin pohja:**
> | Postaus (lyhyt kuvaus) | Pvm | Alusta | Muoto | Pääteema | Hook-kuvio | Impressionit | Tykkäykset | Kommentit | Jaot | Tallennukset |
> 
> Vähintään 5 julkaisua, mieluummin 15+."

### Airtable-taulun rakenne (suositus)

Jos käyttäjällä ei ole vielä `Some-kokeilut`-taulua, ehdota tätä:

| Kenttä | Tyyppi |
|--------|--------|
| Hypoteesi | singleLineText (primary) |
| Testattava muuttuja | singleSelect (Hook-kuvio / Aihe / Aika / Muoto / CTA / Pituus) |
| Alusta | singleSelect |
| Pääteema | singleSelect |
| Pvm | date |
| Postaus-ID (Buffer) | singleLineText |
| ER (engagement rate) % | number |
| Tallennukset | number |
| Kommentit | number |
| Tulos vs. hypoteesi | singleSelect (Vahvisti / Hylkäsi / Sekava / Tarvitsee lisää) |
| Opit | multilineText |
| Päätös: toista? | singleSelect (Toistetaan / Lopetetaan / Viritetään / Lisätestiä) |

Tämä rakenne mahdollistaa myöhemmät kyselyt: "näytä kaikki Hook-kuvio-kokeilut joiden 'tulos' = vahvisti, viime 90 päivän aikana".

---

## Mittariston jaottelu

Jaa metriikat kolmeen ryhmään ennen analyysia:

### Tavoittavuus
- **Impressionit** — kuinka monta näkemiskertaa
- **Tavoittavuus** — uniikit tilit
- **Profiilikäynnit postauksesta**

### Sitoutuminen
- **Tykkäykset** — passiivinen positiivinen signaali
- **Kommentit** — aktiivinen, tärkeämpi kuin tykkäykset
- **Jaot / repostit** — paras orgaaninen levitys
- **Tallennukset** — palaa-aikomus, vahva pitkän aikavälin signaali
- **Engagement rate** = `(tykkäykset + kommentit + jaot + tallennukset) / impressionit × 100`

### Konversio
- **Linkkiklikit** — jos linkki mukana
- **DM:t postauksesta** — usein seuraamatta, kysy käyttäjältä
- **Seuraajat postauksesta** — uusi yleisö suoraan attribuoitavissa

> **Tärkeä:** vertaa AINA engagement rate -prosenttia, ei raakoja lukuja. 50 tykkäystä 500 impressiosta (10 % ER) on parempi kuin 200 tykkäystä 10 000:sta (2 % ER).

---

## Analyysin tuotokset

Tuota kaikki neljä, älä jätä yhtäkään pois.

### 1. Top-suoriutujat (3-5)

Tunnista korkeimman ER:n julkaisut. Diagnosoi miksi toimivat:

- **Aihe:** ajankohtainen / kantaaottava / opettava / paikallinen / henkilökohtainen?
- **Muoto:** thread / yksittäinen / lista / tarina / data?
- **Hook:** mikä kuvio?
- **Ajoitus:** päivä, kellonaika
- **CTA:** vahva kysymys / suora toimintakutsu / ei mitään?

### 2. Bottom-suoriutujat (3-5)

Diagnosoi mitä meni pieleen — kehystä **opiksi, ei epäonnistumisiksi**:
- Heikko hook?
- Aihe ei sovi yleisölle?
- Väärä aika?
- Muoto väärä alustalle?
- Liian myynnillinen?

### 3. Trendianalyysi

Katso koko datasetti:

- **ER-trendi:** kasvaa / pienenee / tasainen?
- **Tavoittavuustrendi:** kasvaa / pienenee?
- **Tahti vs. laatu:** korreloiko julkaisutiheys ER:n kanssa? (Lisää posteja vai parempia posteja?)
- **Sisältömuoto-trendi:** mikä muoto nousee, mikä laskee?

### 4. Toimintaohjeet (3-5)

Jokainen pohjautuu konkreettiseen löytöön — ei geneerisiin neuvoihin. Esim:

> "Tiistain klo 9 julkaisut keräävät keskimäärin 3,2× ER muihin verrattuna — ajasta seuraavat thread-päätös tähän slotiin."
>
> "Numero-hookilla viimeisen kuukauden 4 postausta keräsivät 2,1× tallennukset — kokeile sitä mielipidekirjoituksen avaukseen."
>
> "Kohderyhmäkysymys-CTA:t vetävät 4× kommentit. Lisää loppuun kysymys 'Mitä Hyvinkäällä tarvitsisit lisää?' kahdessa seuraavassa julkaisussa."

---

## Muistion ylläpito

### Uuden kokeilun kirjaus

Kun käyttäjä haluaa kokeilla jotain uutta, kirjaa Airtableen ennen julkaisua (tai heti julkaisun jälkeen):

```
Hypoteesi: [esim. "Numero-hook + paikallinen kytkö = 2× ER vs. baseline"]
Testattava muuttuja: Hook-kuvio
Alusta: Instagram
Pääteema: Koulutus
Pvm: [pvm]
Postaus-ID (Buffer): [tunniste]
[muut kentät täytetään tulosten saapuessa]
```

`Airtable:create_records_for_table` (`Some-kokeilut`-taulu).

### Tuloksen kirjaus

Kun julkaisu on kerännyt riittävästi dataa (3-7 pv):

```
ER %: [arvo]
Tallennukset: [N]
Kommentit: [N]
Tulos vs. hypoteesi: [Vahvisti / Hylkäsi / Sekava]
Opit: [1-2 virkettä]
Päätös: toista? [Toistetaan / Lopetetaan / Viritetään]
```

`Airtable:update_records_for_table`.

### Muistion lukeminen muista skilleistä

Kun `vihrea-some-julkaisu` tai `vihrea-some-sarja` luo uutta sisältöä, ne voivat kysyä tältä skilliltä:

> "Onko aiempaa oppia teemasta X tai hook-kuviosta Y?"

Tämä skilli voi vastata kutsumalla `Airtable:search_records` ja palauttamalla relevantit aiemmat hypoteesit/tulokset.

Esim. ennen "tarinanavaus + opetus" -aiheen julkaisua:

> "Kokeilumuistio kertoo että viime 60 pv:n aikana on tehty 3 vastaavaa kokeilua. 2 vahvistui, 1 sekava. Vahvistuneissa paikallinen kytkös oli mukana — suosittelen lisäämään Hyvinkää-konkretia."

Tämä on **palauttava muisti** joka tekee skill-paketista oppivan ajan myötä.

---

## Output-format

```
## Julkaisuanalyysi — [Aikaikkuna]

**Postauksia analyysissä:** [N]
**Baseline ER:** [X %]
**Trendi:** [Kasvu / Lasku / Tasainen] [%]

---

### Top-suoriutujat
[3-5 julkaisua + diagnoosi]

### Bottom-suoriutujat
[3-5 julkaisua + diagnoosi, kehystettynä oppina]

### Trendit
[3-5 virkettä suunnan kuvauksesta]

### Toiminta
[3-5 numeroitua, konkreettista suositusta]

---

### Muistio: päivitetyt kokeilut
- [hypoteesi 1]: tila → [opit]
- [hypoteesi 2]: tila → [opit]

### Muistio: uudet hypoteesit
- [uusi hypoteesi 1]: testataan seuraavassa julkaisussa
```

---

## Pre-output -tarkistuslista

- [ ] **ER-laskenta oikein** — kaava (tykkäykset + kommentit + jaot + tallennukset) / impressionit × 100
- [ ] **Vertailupohja on käyttäjän oma baseline**, ei toimiala-keskiarvoa
- [ ] **Sample riittävä** — vähintään 5 postausta tai luottamustaso merkitty matalaksi
- [ ] **Trendi-arvio ottaa huomioon recency-bias** — viime päivien postauksilla vähemmän aikaa kerätä metriikoita
- [ ] **Toimintasuositukset viittaavat dataan**, ei yleisiin parhaisiin käytäntöihin
- [ ] **Muistio päivitetty** — Airtable-rivit luotu/päivitetty, tai paikallinen `kokeilut.md` jos fallback
- [ ] **Käyttäjälle selvä mitä toistaa, mitä lopettaa, mitä kokeilla**

---

## Boundaries

- Ei kirjoita uusia julkaisuja — vain analysoi
- Ei aja Buffer-julkaisuja
- Ei muuta kontekstifileä — käyttää sitä vain lukemiseen
- Ei tee yleisiä toimialarajoja — käyttää käyttäjän omaa baselinea
- Ei luo kalenteria — antaa toimintaohjeita, kalenterointi `vihrea-julkaisukalenteri`-skillissä

## Related skills

- **vihrea-konteksti** — antaa MCP-pinon, teemat, kohderyhmän
- **vihrea-some-julkaisu** — voi kysyä muistiosta ennen luonnostelua
- **vihrea-some-sarja** — voi kysyä muistiosta ennen sarjan kirjoittamista
- **vihrea-julkaisukalenteri** — käytä yhdessä: analyysi → kalenterimuutokset
