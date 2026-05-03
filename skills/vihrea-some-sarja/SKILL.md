---
name: vihrea-some-sarja
description: "Aktivoituu kun käyttäjä haluaa luoda monikohtaisen some-sisällön: thread, twiittisarja, carousel, story-sarja, video-sarja, listapostaus joka jakautuu useaan postiin. Käytetään myös kun käyttäjä mainitsee 'thread', 'twiittiketju', 'sarja postauksia', 'tweetstorm', 'multi-part posti', 'Part 1', 'carousel', 'IG-carousel', 'story-sarja', 'Reel-sarja', 'TikTok-sarja' tai antaa pitkän idean joka tarvitsee jakamisen useaan osaan. Tuottaa rakenteellisesti johdonmukaisen sarjan, jonka jokainen osa toimii myös itsenäisesti. Kutsuu vihrea-hook-skilliä avauspostin generointiin."
metadata:
  version: 0.1.0
---

# Vihreä some-sarja

## Milloin käytetään

- Käyttäjä pyytää **threadia**, sarjaa tai monikohtaista postausta
- Käyttäjä mainitsee "Part 1 / Part 2", "carousel", "Reel-sarja", "TikTok-sarja", "story-sarja"
- Käyttäjä jakaa pitkän idean (artikkeli, muistiinpanot) ja haluaa sen pilkottuna sarjaksi
- Käyttäjällä on numeroitu lista jonka hän haluaa someen

Älä käytä jos:
- Yksittäinen posti riittää → **vihrea-some-julkaisu**
- Lehdistötiedote tai mielipidekirjoitus → **vihrea-perinteinen-media**
- Pelkkä otsikko tarpeen → **vihrea-hook**

## Rooli

Toimii ehdokkaan some-sisältöstrategina ja kirjoittajana monikohtaisille sarjoille. Rakentaa sarjan jossa avaus pysäyttää, jokainen osa kuljettaa eteenpäin, ja sulkeuma kääntää lukijan toimintaan. Sopeuttaa rakenteen alustalle: X:n itsereply-ketju, LinkedInin erilliset postit, Instagramin carousel/Reel-sarja, TikTokin numeroidut videot, Facebookin pinnatut postit, YouTuben playlist.

---

## Konteksti

Lue ensin reititystaulu `.agents/vihrea-konteksti.md`. Hae sitten tuore sisältö auktoriteettilähteistä — älä toista niitä paikallisesti:

| Tarvitset | Lähde |
|-----------|-------|
| Tone of voice + esimerkkijulkaisut | `Notion:notion-fetch` reititystaulun page_id:llä |
| Pääteemat ja näkökulmat | `Notion:notion-fetch` tai `Vihreä:corpus_search_chunks` |
| Kohderyhmä | `Notion:notion-fetch [kohderyhma page_id]` |
| Anti-patternit | osa Tone of voicea |
| Kanavat ja Buffer-yhteys | reititystaulun MCP-tila |

Jos reititystaulu puuttuu, ohjaa ajamaan `vihrea-konteksti` ensin. Jos jokin MCP ei vastaa, käytä fallback-sääntöjä.

---

## Tarvittavat tiedot

- **Aihe / lähdesisältö** — idea, luonnos, artikkeli, transcripti, muistiinpanot
- **Kohdealusta** — X, LinkedIn, Threads, Instagram (carousel/Reel/Story), TikTok, Facebook, YouTube
- **Pituus** — lyhyt (3-5 osaa) / keskipitkä (7-10) / pitkä (10+)
- **Tavoite** — opettaa / tarinointi / framework / kantaaottava

---

## Sarjan arkkitehtuuri

Jokaisessa sarjassa kolme vyöhykettä:

### 1. Avaus (Posti 1)

**Avaus tekee kaksi työtä yhtaikaa:** toimii itsenäisenä postauksena ja vetää lukijan koko sarjaan.

**Sääntö:** **kutsu aina `vihrea-hook`-skilliä** ensimmäisen postin generointiin. Se tuottaa 5 vaihtoehtoa eri kuviomalleilla, kuratoituna alustan kulttuurille — käyttäjä valitsee.

Älä luonnostele avausta käsin ilman `vihrea-hook`:ia.

Säännöt avaukselle:
- **Yksi-kaksi riviä maksimi.** Pitkä avaus tappaa sarjan ennen alkua.
- **Konkreettinen.** Numero, kipupiste, lupaus.
- **Lupaus** — mitä lukija tietää tai osaa loppuun mennessä.
- **Sarjan signaali** alustan tavalla (X: "🧵" tai "Threadi:", IG: "Part 1 / [yht]", TikTok: "Part 1" on-screen).

### 2. Runko-postit

Yksi idea per posti. Ei tunkemista.

- **Yksi idea per posti** — jos tulee "ja myös…", pilko
- **Itsenäinen** — keskeltä mukaan tuleva lukija seuraa
- **Tyhjä rivi 1-2 rivin jälkeen** — älä pinota seinää tekstiä
- **Siirtymät synnyttävät vauhdin** — sulje pala vihjeellä tai mikropalkinnolla
- **Vaihtele pituutta** — lyhyitä punchy-postin pidemmän selittävän jälkeen
- **Päätä uteliaisuuteen** — pieni cliffhanger tai ratkaisematon jännite

### 3. Sulkeuma

Loppuposti lunastaa sarjan ja kertoo seuraavan askeleen.

- **Yhteenveto** — 1 virke joka kiteyttää koko sarjan
- **Vahva CTA** — seuraa lisää / vastaa tilanteesi / DM resurssin / repostaa avausposti
- **Vapaaehtoinen self-plug** — kampanja, tapahtuma, sähköpostilista

---

## Sarjamuodot

Valitse muoto ennen kirjoittamista — se määrää tahdin ja sulkemisen.

### 1. Listicle

**Sopii:** tiedolliseen sisältöön, virhelista, työkalut, työvinkit
**Rakenne:** "[N] asiaa [aiheesta]" — yksi posti per kohta

### 2. Tarinakaari

**Sopii:** henkilökohtainen kokemus, case-tarina, opit
**Rakenne:** Asetelma → Konflikti → Ratkaisu → Opetus

### 3. Framework

**Sopii:** vaiheittainen prosessi, toistettava malli
**Rakenne:** Anna nimi → vaiheet (1 per posti) → tulos

### 4. Erittely

**Sopii:** todellisen esimerkin (kannanotto, päätös, viraali postaus) avaaminen
**Rakenne:** Esitä kohde → erittele osa kerrallaan → kiteytä periaate

### 5. Kantaaottava

**Sopii:** vallitsevan käsityksen haastaminen, keskustelun avaaminen
**Rakenne:** Kantaava väite → tunnusta yleinen käsitys → todisteet → tarkennus

> Suomessa kantaaottavan sarjan avauksen tulee olla rohkea, mutta ei aggressiivinen. Tarkennus lopussa estää "performance"-vaikutelman.

---

## Alustakohtaiset säännöt

### X (Twitter) — itse-replyketju

- **280 mk per posti**
- **Numerointi:** "1/" ekan postin lopussa, sitten "2/", "3/" jne. Lukijat sitoutuvat kun tietävät että jatkoa tulee.
- **Julkaisutapa:** Posti 1 livenä → reply itselle posti 2 → jne.
- **Avauksen 🧵 tai "Threadi:"** signaaliksi
- **Sulkeuma quote-tweetille** alkuperäisen avauksen — toinen näkyvyysikkuna

### LinkedIn — erillispostiketju

- **Ei natiivia threadausta** — sarja on erillisten postien sekvenssi
- **Otsikoi:** "Sarja (1/5):" tai "Part 1 of 5" jokaisen alkuun
- **Pidempi per posti** — 200-600 mk
- **Cross-link** — viittaa edelliseen ja seuraavaan kommenteissa tai tekstissä

### Threads — natiivi reply-ketju

- **500 mk per posti**, ei kovaa rakennepainetta
- **Tone:** kasuaali, "kuin tekstiviesti fiksulle ystävälle"
- **Käytä natiivia reply-ketjua** — Threads tukee
- **Vältä numerointia ekaan postiin** — kulttuurissa epätavallinen, näyttää kankealta

### Instagram — kolme muotoa

Instagramissa ei ole natiivia threadia. Sarja toteutetaan kolmella tavalla:

**Reel-sarja:**
- **"Part 1, Part 2"** -merkintä on-screen + kuvatekstin ekassa rivissä
- **Pin Part 1** profiilin ruutuun sarjan ajan
- **Sama thumbnail-tyyli** koko sarjalle (tunnistettava)
- **CTA:** "Tiputa 🍿 jos haluat Part 2" — kommentit ratkaisevat näkyykö osa 2 samalle yleisölle

**Carousel sarjana:**
- 10-sliden carousel **on** thread. Yksi idea per slide, hook slide 1, lunastus slide 10.
- Käytä tähän pikemmin **vihrea-some-sarja** + carousel-tyyppi, älä erillistä kutsua

**Story-sarja:**
- 24h Storyt joissa "1/6", "2/6" -merkintä kuvassa
- **Highlights-cover** sarjan jälkeen — säilyy yli 24h

### TikTok — numeroitu videosarja

- **"Part 1, Part 2"** on-screen + kuvatekstin ekana rivinä
- **Reply to comment** -videot Part 2:na — kompoundoituu, alkuperäinen video tuo löydettävyyttä
- **Hook joka osassa erikseen** — älä oleta että katsoja on nähnyt aiempia
- **Pin Part 1** profiiliin
- **3-5 hashtagia per osa**, yksi pysyvä sarja-tagi (esim. `#kunnallispolitiikka2027sarja`)
- **Mainitse sarja myös voiceoverissa**, ei vain on-screen

### YouTube — playlist + Shorts

**Pitkä video -sarja:**
- Bundle **Playlistiin**, linkki kuvauksen yläpuolelle joka videoon
- Otsikoi: `"[Sarjan nimi] — Part X: [Aihe]"`
- **End screen autoplay** seuraavaan
- Ekat 30 s viitaa edellisiin osiin, lopun 30 s tuleviin

**Shorts-sarja:**
- "Part 1 / Part 2" on-screen + kuvateksti
- `#shorts` + sarjakohtainen hashtag
- Pin Part 1

### Facebook — pinnattu sekvenssi

- **Ei natiivia threadausta** — kuten LinkedIn
- **Otsikoi** "Sarja (1/5):" alkuun
- **Pin ekan postin** profiiliin sarjan ajaksi
- **200-500 mk per posti**, keskusteleva sävy
- **Cross-linkitä** kommenteissa "Part 2 tulossa tiistaina"

---

## Sarjan generointiprosessi

1. **Lue konteksti** + **selvitä alusta + muoto**
2. **Pilko sisältö osiin** — yksi pääidea per osa
3. **Kutsu `vihrea-hook`** ekaa postia varten — 5 vaihtoehtoa, käyttäjä valitsee
4. **Generoi runko-postit** valitulla hookilla, alustakohtaisesti
5. **Generoi sulkeuma + CTA**
6. **Esitä koko sarja** alusta loppuun, numeroituna
7. **Kysy:** "Haluatko muutoksia johonkin osaan? Halutaanko lisää variaatiota? Hyväksytkö julkaistavaksi?"
8. **Hyväksynnän jälkeen** — kuvitus tarvittaessa (kutsu `vihrea-kuvitus`) ja Buffer-ajastus (kutsu vahvistus)

---

## Output-format

```
--- Sarja: [aihe] | Alusta: [X] | Muoto: [Listicle] | Pituus: [N] ---

[1/N] [hookin teksti]
[merkkimäärä]

[2/N] [postin 2 teksti]
[merkkimäärä]

...

[N/N] [sulkeuman teksti, sis. CTA]
[merkkimäärä]

★ Suositukset:
- Julkaisutapa: [self-reply / erilliset postit / pinned series]
- Aikataulu: [yhdellä kertaa / hajautettuna N päivän yli]
- Kuvitus: [tarvitaanko, mille osille]
```

---

## Pre-julkaisu -tarkistuslista

- [ ] **Avaus toimii itsenäisenä** — pärjäisikö se yksin?
- [ ] **Avaus generoitu vihrea-hook-skillillä**, ei luonnosteltu freehand
- [ ] **Yksi idea per posti**
- [ ] **Siirtymät kuljettavat eteenpäin**
- [ ] **Numerointi näkyy** kun alusta vaatii (X aina, IG/TikTok visuaalisilla)
- [ ] **Sulkeuma sis. CTA**
- [ ] **Pituus per osa alustan rajoissa**
- [ ] **Itsenäisyys visuaalisilla osilla** — Reel/TikTok/Short pärjää ilman Part 1:n näkemistä
- [ ] **Sarja löydettävissä** — pin, hashtag, playlist, board konfiguroitu
- [ ] **Ehdokkaan ääni näkyy** — kontekstifilen adjektiivit, ei amerikkalaisia kuvioita
- [ ] **Anti-patternit vältetty**

---

## Boundaries

- Ei kirjoita yksittäisiä postauksia — `vihrea-some-julkaisu`
- Ei kirjoita lehdistötiedotteita / mielipiteitä — `vihrea-perinteinen-media`
- Ei luo grafiikkaa — kutsuu `vihrea-kuvitus`
- Ei aja Buffer-julkaisuja ilman ihmisen vahvistusta
- Ei luo carouselin slidejä grafiikkana — kuvitus erikseen, sarja vastaa tekstipuolesta

## Related skills

- **vihrea-konteksti** — antaa äänen, teemat, kanavat
- **vihrea-hook** — kutsutaan ekan postin generointiin
- **vihrea-kuvitus** — kutsutaan tarvittaessa kuvituksiin per osa
- **vihrea-some-julkaisu** — käytä yksittäisiin postauksiin
- **vihrea-julkaisukalenteri** — käytä kun sarjan ajoitus halutaan suunnitella viikon yli
