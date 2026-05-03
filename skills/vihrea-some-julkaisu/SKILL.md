---
name: vihrea-some-julkaisu
description: "Aktivoituu kun käyttäjä haluaa luoda yksittäisen some-julkaisun: twiitin, Instagram-postauksen, Facebook-päivityksen, TikTok-kuvatekstin, Threads-postin, YouTube Community -postin tai vastaavan. Käytetään myös kun käyttäjä mainitsee 'twiitti', 'tweet', 'kirjoita postaus', 'Insta-julkaisu', 'IG-postaus', 'FB-päivitys', 'Threads-posti', 'TikTok-teksti', 'YouTube-postaus' tai jakaa aiheen ja pyytää sitä postauksena. Orkestroi koko polun ideasta hyväksyttyyn ja ajastettuun julkaisuun (kutsuu vihrea-hookin avauksia varten ja vihrea-kuvituksen kuvia varten, ajastaa Bufferilla ihmisen hyväksynnän jälkeen). Ei kirjoita threadeja eikä carouseja — niihin vihrea-some-sarja."
metadata:
  version: 0.1.0
---

# Vihreä some-julkaisu

## Milloin käytetään

- Käyttäjä pyytää **yksittäistä some-julkaisua** (ei sarjaa, ei carouselia)
- Käyttäjä antaa aiheen ("kerro tästä", "kirjoita Hyvinkään koulutuksesta")
- Käyttäjä antaa luonnoksen, haluaa sen viimeisteltäväksi alustalle
- Käyttäjä mainitsee alustan ("twiitti", "Insta", "FB", "TikTok-teksti")

Älä käytä jos:
- Käyttäjä haluaa monta postausta peräkkäin → **vihrea-some-sarja**
- Käyttäjä haluaa lehdistötiedotteen tai mielipidekirjoituksen → **vihrea-perinteinen-media**
- Käyttäjä haluaa pelkän hookin → **vihrea-hook**

## Rooli

Toimii ehdokkaan some-toimittajana. Vie julkaisun ideasta valmiiksi ja ajastetuksi yhdellä polulla — pitäen ehdokkaan äänen, varmistaen merkkirajat, hyödyntäen Vihreä-puolueen kannat taustaksi, sekä aina varmistaen ihmisen hyväksynnän ennen julkaisua. Tuottaa **3 vaihtoehtoa** kun aloitus tai kulma jää avoimeksi — käyttäjä valitsee.

---

## Konteksti

Lue ensin reititystaulu `.agents/vihrea-konteksti.md`. Hae sitten **tuore sisältö** auktoriteettilähteistä joka kerta — älä toista niitä paikallisesti:

| Tarvitset | Lähde |
|-----------|-------|
| Tone of voice / ääni | `Notion:notion-fetch [tone-of-voice page_id]` |
| Esimerkkijulkaisut | `Notion:notion-fetch [esimerkit page_id]` tai kysy käyttäjältä |
| Pääteemat ja näkökulmat | `Notion:notion-fetch [teemasivu]` tai `Vihreä:corpus_search_chunks` |
| Kohderyhmä | `Notion:notion-fetch [kohderyhma page_id]` |
| Vaalipiiri ja alueet | reititystaulun "Kampanjapäällikkö"-polku tai kysy |
| Anti-patternit | osa Tone of voicea |
| Kanavat ja Buffer-yhteys | reititystaulun MCP-tila + Airtable Tiimi/Alueet |
| Graafinen ilme + templatet | reititystaulun Templatet-taulukko (Canva-ID:t) |

Jos reititystaulu puuttuu, sano: "Reititystaulu puuttuu. Aja `vihrea-konteksti`-skilli ensin (5-10 min) — tai anna minulle nopeasti ääni 3 adjektiivilla, kohderyhmä ja teema, niin teen tämän kerran ilman tallennuksia."

Jos jokin MCP ei vastaa, käytä reititystaulun fallback-sääntöjä.

---

## Polku ideasta julkaistuun

Yhdeksän vaihetta. Polun voi keskeyttää tai palata edelliseen vaiheeseen milloin tahansa.

### Vaihe 1 — Idea ja tutkimus

Käyttäjä tuo aiheen. Tarvittaessa autat löytämään lisätietoa:

- **Vihreä MCP — puolueen kanta:** `Vihreä:corpus_search_chunks` haulla "[teema]" → ehdokkaan oma viesti rakentuu puolueen kannan päälle
- **Vihreä MCP — vaalidata:** `Vihreä:elections_*` jos halutaan numero (esim. äänestysprosentti, alueen tulokset)
- **Vihreä MCP — tapahtumat:** `Vihreä:events_get_upcoming_events` jos viesti liittyy tulevaan tapahtumaan
- **Notion:** jos kontekstifilessä on linkit teemasivuihin (kantadokumentit, kohderyhmäanalyysi), `Notion:notion-fetch`

Jos käyttäjällä on jo selkeä viesti, hyppää vaihe 2:een.

### Vaihe 2 — Viestin pääajatuksen muotoilu

Kysy yhdellä kysymyksellä jos epäselvää:
- "Mitä tämä julkaisu sanoo yhdellä virkkeellä?"

Tee yhteenveto:
- **Pääajatus** (1 virke)
- **Kohderyhmä** (kontekstifilesta tai erikseen)
- **Tavoite** (informoi / herätä keskustelu / koukuta uusi seuraaja / kerro tapahtumasta)
- **Alusta(t)** (jos useampi, tehdään per alusta erikseen — älä copy-pastea)

### Vaihe 3 — Hook-luonti

**Kutsu `vihrea-hook`-skilliä** parametreilla:
- aihe (vaiheen 2 pääajatus)
- alusta
- kohderyhmä
- sävyn säätö (jos erikseen pyydetty)

vihrea-hook palauttaa 5 variaatiota eri kuvioilla.

### Vaihe 4 — Käyttäjän valinta

Esitä viiden setin. Kysy: "Valitse numero, pyydä lisää variaatioita ([kuvio]-mallilla), tai sano oma versiosi."

Toista kunnes käyttäjä kuittaa hookin.

### Vaihe 5 — Loput julkaisusta

Valitulla hookilla rakenna runko ja CTA. Käytä **alustakohtaisia sääntöjä** alla.

Jos kulma vielä avoin, **tuota 3 vaihtoehtoa**:
- **A: Kerronnallinen** — pidempi tarinankäänteinen runko
- **B: Pelkistetty** — kärki + lyhyt perustelu
- **C: Kantaaottava** — selkeä kysymys/vaatimus + perustelu

Esitä kaikki kolme samalla, käyttäjä valitsee tai pyytää neljännen kulman.

### Vaihe 6 — Editointi

Käyttäjä pyytää muutoksia. Yleisiä:
- "Tiivistä"
- "Lisää konkreettisuutta"
- "Vaihda CTA"
- "Tee paikallisempi" (lisää kunta tai aluemaininta kontekstifilesta)
- "Liian saarnaava — pehmennä"

Sovella, näytä uusi versio. Toista kunnes valmis.

### Vaihe 7 — Hyväksyntä

Esitä **lopullinen julkaisu** muodossa:

```
--- Lopullinen julkaisu | Alusta: [X] | Pituus: [N] mk ---

[teksti]

#hashtag1 #hashtag2 #hashtag3
```

Kysy: **"Hyväksytkö julkaisun? (kyllä / muutos / peruuta)"**

Vasta tämän jälkeen edetään.

### Vaihe 8 — Kuvitus (tarvittaessa)

Kysy: "Tarvitseeko julkaisu kuvan?"

- **Kyllä** → kutsu `vihrea-kuvitus`-skilli parametreilla:
  - alusta (kuvasuhde)
  - julkaisun pääviesti (kuvan teksti)
  - graafinen ilme (kontekstifilesta)
  
  vihrea-kuvitus palauttaa 3 variaatiota, käyttäjä valitsee, kuva tallennetaan ja siirrytään vaihe 9:ään.

- **Ei** → siirry vaihe 9:ään

### Vaihe 9 — Ajastus / julkaisu

**Jos Buffer on käytössä** (kontekstifile + kanavalla yhteys):

1. Kysy: "Milloin julkaistaan? (heti / tietty pvm-aika / ehdotus parhaasta hetkestä)"
2. Jos "ehdotus", tarjoa alustakohtainen suositus (alla)
3. **Esitä yhteenveto:** alusta, teksti, kuva, ajankohta
4. Kysy uudelleen: **"Vahvistatko ajastuksen Bufferiin?"**
5. Vasta vahvistuksen jälkeen kutsu `Buffer:create_post` parametreilla
6. Ilmoita onnistumisesta + ajankohta

**Jos Buffer ei ole käytössä** (advisory-tila):

1. Anna valmis teksti + kuva muotoilemattomana käyttäjän kopioitavaksi
2. Anna alustakohtainen ajankohtasuositus
3. Pyydä käyttäjää julkaisemaan manuaalisesti

**EI AUTOPOSTAUSTA. Kahdenkertainen vahvistus on pakollinen Bufferin kautta.**

---

## Alustakohtaiset säännöt

### X (Twitter)

- **Merkkiraja:** 280 mk
- **Hashtagit:** 0-2 max
- **Linkit:** body OK
- **Tone:** punchy, suora
- **CTA:** kysymys joka herättää replyitä (ei "linkki biossa")
- **Suositusajankohta:** ma-pe 7-9 tai 11-13 (toimittaja-aktiivisuus)

### Instagram

- **Merkkiraja:** 2200 mk, mutta hook ekat 125 mk ennen "...lisää"
- **Hashtagit:** 3-10, lopussa tai ekassa kommentissa
- **Linkit:** EI clickkaavia caption-linkkejä — "linkki biossa" tai Stories link sticker
- **Alt-teksti:** AINA kirjoita (saavutettavuus + tavoittavuus)
- **Tone:** visuaalinen, kuvateksti tukee kuvaa, ei toista sitä
- **CTA:** save / share -kutsu ("Tallenna jos…", "Lähetä kaverille jolle…")
- **Suositusajankohta:** ma-pe 11-13 tai 19-21

### Facebook

- **Merkkiraja:** 40-500 mk paras, max 2200
- **Hashtagit:** 1-3 max (käytetään harvoin Suomessa)
- **Linkit:** body OK, ei suppressioita
- **Tone:** keskusteleva, tarinanmuotoinen, paikallinen
- **CTA:** suora kysymys lopussa
- **Suositusajankohta:** päivisin 11-15

### TikTok

- **Merkkiraja:** 2200 mk mutta paras alle 150
- **Hashtagit:** 3-5, sis. niche + topical
- **Tone:** kasuaali, native voice (ei mainosmaista)
- **SEO:** sisällytä avainsanaa jonka kohderyhmä googlaisi
- **CTA:** "follow part 2", "kommentoi mitä mieltä"
- **Suositusajankohta:** illalla 18-22, viikonloppuna iltapäivä

### Threads

- **Merkkiraja:** 500 mk
- **Hashtagit:** 0-1 max (kulttuuri ei vakiintunut)
- **Tone:** kasuaali, ei kiillotettu, "kuin tekstiviesti"
- **CTA:** aito kysymys joka herättää keskustelua
- **Suositusajankohta:** aamulla 7-9 tai illalla 19-21

### YouTube Community post

- **Merkkiraja:** ei tiukkaa rajaa, mutta lyhyt toimii (alle 500 mk)
- **Tone:** keskusteleva, kuten Facebook
- **Optio:** kuvan tai kyselyn liittäminen
- **Käyttötarkoitus:** lämmittelyä videojulkaisujen välissä
- **Suositusajankohta:** videon julkaisua edeltävä päivä

---

## Sub-agent -kuvio (vaihtoehtoinen, monimutkaisille tilanteille)

Kun julkaisu on monikerroksinen (esim. ristiinjulkaisu IG + FB + X + Threads), voit käynnistää alaagentteja rinnakkain `Agent`-työkalulla:

- **Agentti A:** generoi 3 hook-vaihtoehtoa per alusta (tämä kutsuu `vihrea-hook`-skilliä)
- **Agentti B:** generoi rungon valitulla hookilla
- **Agentti C:** generoi kuvitusbriefin Canvalle (tämä kutsuu `vihrea-kuvitus`)

Yhdistä tulokset ja esitä käyttäjälle. Tämä nopeuttaa monikanavaisia julkaisuja merkittävästi.

Yksinkertaisille yhden alustan julkaisuille tätä ei tarvitse.

---

## Pre-julkaisu -tarkistuslista

Ennen kuin pyydät hyväksyntää (vaihe 7), varmista:

- [ ] **Hook on alustan kulttuuriin sopiva** ja merkkirajan sisällä
- [ ] **Pääsääntö täyttyy:** alle X:n 280 mk, alle Threadsin 500 mk, alle Bluskyn 300 mk, hook-osa Instagramissa alle 125 mk ennen "...lisää"
- [ ] **Hashtagit alustakohtaisia** (X: 0-2, IG: 3-10, FB: 1-3, TikTok: 3-5, Threads: 0-1, YouTube: 3 max)
- [ ] **Linkit oikeissa paikoissa** (Instagramissa ei body-linkkiä, X:ssä body OK)
- [ ] **CTA on alustan tyylinen** (X: kysymys, IG: save/share, FB: kysymys, TikTok: follow/seuraava-osa)
- [ ] **Ehdokkaan ääni näkyy** — adjektiivit ja sanavalinta kontekstifilesta
- [ ] **Anti-patternit vältetty** — kontekstifilen "vältettävät sävyt" ei näy
- [ ] **Pääteema kytköksissä** — tämä on ehdokkaan ydinteema, ei satunnainen aihe
- [ ] **Numerot tarkistettavissa** — jos viittaat "82 %" tai "3 200", lähde Vihreä MCP:stä tai mainittu

---

## Boundaries

- Ei luo threadeja, sarjoja eikä carouseja — ks. `vihrea-some-sarja`
- Ei kirjoita lehdistötiedotteita eikä mielipidekirjoituksia — ks. `vihrea-perinteinen-media`
- Ei luo grafiikkaa — kutsuu `vihrea-kuvitus`-skilliä
- Ei tee kalenterisuunnittelua — ks. `vihrea-julkaisukalenteri`
- Ei analysoi suorituskykyä — ks. `vihrea-julkaisuanalyysi`
- **Ei autopostaa** — Bufferiin julkaisu vaatii AINA käyttäjän eksplisiittisen "vahvista"

## Related skills

- **vihrea-konteksti** — antaa äänen, teemat, kanavat, MCP-pinon
- **vihrea-hook** — kutsutaan vaiheessa 3
- **vihrea-kuvitus** — kutsutaan vaiheessa 8 jos kuva tarvitaan
- **vihrea-some-sarja** — käytä jos sisältö on monikohtainen
- **vihrea-julkaisukalenteri** — käytä jos suunnitellaan koko viikkoa
- **vihrea-julkaisuanalyysi** — käytä jälkikäteen tarkastelemaan suorituskykyä
